# [Pitch] Metadata that build plugins publish to other plugins

> **Status:** draft of a pitch for the Swift Forums (*Development → Package Manager*), not yet
> posted. Kept here so it can be revised before posting. It comes out of the design work in
> swift-wire's module-scoped bindings proposal ([#514](https://github.com/swift-wire/swift-wire/pull/514)),
> whose spikes supply the build-system measurements below, observed on Swift 6.4.1 under both the
> `swiftbuild` and `native` build systems unless it says otherwise. The generated-names case and
> its line counts come from [wire-open-api](https://github.com/swift-wire/wire-open-api)'s
> `WireOpenAPINaming` and `NamingGoldenTool`. The
> design under *Possible solutions* is a sketch for discussion, not a settled API.

## Introduction

A build tool plugin generates code for one target. Some generators need to know what other targets
in the build contain: which ones carry an API document, which registrations they make, which types
they expect someone else to construct. Others generate code against symbols another plugin
emitted, and need to know what that plugin actually named them. Today a plugin can read another
target's **sources**. It can't read what another **plugin produced**, whether on that target or
its own, and it can't tell whether a target applied a plugin at all.

This pitch proposes two small additions to the PackagePlugin API:

1. **Published metadata:** a build command can mark some of its outputs as metadata of its target,
   each labelled with a schema that identifies its format. Another plugin, on a dependent target or
   on the same one, looks the metadata up by schema and passes it as an input to its own build
   commands. SwiftPM resolves the lookup after every plugin has planned, so the work is ordered
   correctly whatever order the plugins are listed in.
2. **Applied-plugin introspection:** a plugin can see which plugins each target in its dependency
   closure applies.

Neither one lets a plugin write into another target or affects how a dependency is built. A library
is still built once for every target that depends on it.

## Motivation

### Generators that span modules

Many code generators work on one target in isolation: protocol buffers, OpenAPI clients, asset
catalogues. Others need a view of the program as a whole:

- **Dependency injection and composition.** A library declares the services it provides and the
  ones it needs. The executable's generator has to see every library's declarations to wire them
  together, validate the graph, and report a missing or duplicated service at build time.
- **Registries and extension points.** A target declares an extension point, such as a list of
  route contributors or middleware, and other targets contribute to it. Whoever collates the list
  needs to know every contributor, and to report an empty or duplicated contribution.
- **Protocol conformances split across modules.** A server generated from one API document
  requires one type that implements every operation. When the operations are implemented in
  several libraries, something has to check that together they implement each operation exactly
  once.

In every one of these cases, the library's plugin knows something the root's plugin needs, and there
is no supported way to pass it on. The same gap appears between two unrelated plugins; see *Plugins
that build on another plugin's output* below.

Other ecosystems show where libraries end up without a build-time channel. Rust's `inventory` and
`linkme` crates collect registrations in linker sections and discover them when the program runs.
That works, but every check a build-time generator could have made (a missing service, a
duplicate, a cycle) turns into a run-time failure, or into no failure at all. Swift libraries that
need whole-program registration face the same pressure today.

### A specific case: making sure package-level wiring is included

Here is one case in detail, because it shows that just reading sources isn't enough.

A package can keep some wiring internal to itself: registrations at `package` access contributed by
several of its targets, collated by one designated target in the package (call it the
*aggregator*). An app that depends on one of those targets but not on the aggregator gets a program
in which those registrations are **silently absent**. Nothing fails to compile, because nothing in
the app refers to them.

The app's plugin should catch this and report it: "`StoreCore` takes part in package-level wiring
for package `store`, but no aggregator for `store` is part of this build." It can't. In a dependency
build, a plugin's view of another package is pruned to what that package's products reach, so the
aggregator isn't visible. The participating target's own plugin knows it takes part, because it
generated code for exactly that. If that target could publish one fact, "I take part in package-level
wiring for `store`", the app's plugin could find the claim and check that a matching aggregator is
present.

### Plugins that build on another plugin's output

The second family of cases doesn't involve composing a program. One plugin generates code that
refers to symbols another plugin generated, and it needs to know what that plugin actually named
them.

wire-open-api is an example. swift-openapi-generator turns an OpenAPI document into Swift types,
and wire-open-api's plugin generates the glue that adapts hand-written handlers to those types. To
emit `Operations.GetTask.Input`, `input.path.userId` or an `Output` case such as `.created`, it has
to know exactly what names the OpenAPI generator gave to each operationId, parameter and status
code. Those names come from a transform inside the generator's internal `_OpenAPIGeneratorCore`
module. The generator's public `NamingStrategy` is only a two-case enum that says which strategy to
use; it carries none of the behaviour.

So wire-open-api keeps a **transcription** of two internal parts of the generator:

- `SafeNameGenerator` and `HTTPStatusCodes`, about 390 lines, copied line by line so that a future
  upstream diff stays readable.
- A tool of about 360 lines that runs the real generator over a corpus document, extracts the names
  it produced, and diffs them against a golden table in CI.
- A specification of the naming rules, since the copy now needs one of its own.

None of this checks anything about wire-open-api itself. It exists only to predict another tool's
output. When the prediction is wrong, the symptom is "cannot find type `Operations.Foo`" inside
generated code, and it appears when the generator changes, not when wire-open-api does. The
generator's configuration also affects the names (its naming strategy, and name overrides), so the
consuming plugin has to find and parse the producer's configuration file as well.

There are two ways to remove the copy. Other ecosystems use both, and they suit different
producers:

- **The producer publishes its naming as a library.** This is the established answer where it has
  been solved. `protoc-gen-go-grpc` refers to types `protoc-gen-go` generates, and neither reads the
  other's output: both link `protogen`, which computes Go names from a proto descriptor. GraphQL
  Code Generator's plugins share a naming function in the same way. It works best when everything
  that affects naming is in the shared input. A proto file's `go_package` option sits in the
  `.proto` file itself, which every plugin receives already parsed. For swift-openapi-generator,
  some of the naming inputs live in the generator's own configuration file (the naming strategy and
  name overrides), so a consumer of a naming library still has to find and parse that file. The
  producer also has to commit to its naming internals as public API. **This route needs no SwiftPM
  change**, and for wire-open-api it is worth pursuing with the generator's maintainers whatever
  happens to this pitch.
- **The producer publishes what it generated.** The generator already knows the answer, because it
  just produced the names. If it could publish a name map (operationId to Swift names, response to
  `Output` case, response to `Headers` type), every plugin building on its output would read the
  names instead of re-deriving them. The map records the result, configuration included, and
  freezes only its own format, not the algorithm behind it. This is the route that needs SwiftPM's
  help, and it's the one this pitch is about.

Either route would replace about 750 lines of copied logic and test machinery. This pitch doesn't
claim metadata is always the better of the two. It claims SwiftPM should make the second route
possible, because for some producers it's the only one that doesn't freeze their internals.

This case has two features the composition case doesn't:

- **The producer is someone else's plugin.** Published metadata only helps here if producers adopt
  it. That makes the case for a supported, documented mechanism that a widely used generator would
  be willing to commit to, rather than a convention between plugins from one author.
- **Producer and consumer may run on the same target.** The two plugins sometimes run on the same
  target and sometimes on different ones. In the multi-module layout, the OpenAPI generator runs on
  the target that owns the document, and the consuming plugin runs on a target that depends on it.
  In a single-module app, both plugins run on the same target. Metadata should be visible in both
  arrangements.

## The problem today

There are five existing ways to move information between plugins. Each has a cost that
grows with the size of the program.

**1. Read the other target's plugin outputs.** There is no API for this.
`SourceModuleTarget.pluginGeneratedSources` and `pluginGeneratedResources` were empty for every
dependency target we inspected, including one whose plugin outputs existed on disk. The output paths
can be guessed from the build directory layout. The only arrangement that ordered correctly under
both build systems was a guessed path declared as an input, plus a target dependency. That relies on
an undocumented layout, and other arrangements ordered differently under the two build systems.

**2. Re-derive from source.** This is what works today. The consuming plugin reads the dependency's
sources and runs the same analysis the dependency's own plugin ran. Plugins can read the sources of
direct, transitive and cross-package dependencies, including non-Swift files. It's fast enough: a
500-file dependency re-parses in about 50 ms. Its costs are structural, though:

- Two derivations of the same facts can drift apart. To make a mismatch fail at one clear point
  rather than as scattered "no member" errors, our design ended up with the library emitting a
  witness symbol named after a hash of what it generated, for the root to reference.
- It can't work for a dependency shipped without sources.
- It can't see facts that only the producing plugin's configuration determines.

**3. A committed manifest.** A command plugin writes the library's surface to a file that is
committed and checked in the build, like a golden file. It works, but it adds a step to every edit
and puts generated state under version control.

**4. A resolve step outside the build.** A command plugin resolves the whole program and writes a
view that each target's plugin reads. We spiked this, and it fails quietly in common setups:

- Xcode with DerivedData in its default location doesn't find the view, and the build *succeeds
  without it*. This was inferred from a run with DerivedData moved, not tested directly.
- A stale view was caught only by a build command that declared the sources as inputs. A plan-time
  diagnostic caught it under `swiftbuild` but not under `native`.
- SourceKit-LSP reported a missing view only in its log.

**5. Transcribe the producer's logic.** When the facts belong to another project's plugin, as with
generated names, the consumer copies the producer's internal code and pins it to the producer's
real behaviour with golden tests. This is re-deriving from source with a worse failure mode: the
copy breaks when someone else ships a release, and the consumer has to track the producer's
configuration format as well as its algorithm.

**And separately: did that target apply a plugin?** A plugin can't ask. A generator that expects
each participating library to run its plugin can't tell "this library has nothing to publish" from
"this library forgot to apply the plugin". The second case shows up as an unhelpful compile error in
generated code, far from the cause.

## Possible solutions

### Published metadata

A build command can mark some of its declared outputs as **published metadata** of the target it
runs for. Each item is labelled with a **schema**: an identifier for the format of the file, chosen
by whoever defines that format, not by the plugin that happens to write it.

```swift
// In the library's plugin.
let surface = context.pluginWorkDirectoryURL.appending(path: "surface.json")
return [
    .buildCommand(
        displayName: "Generating composition surface for \(target.name)",
        executable: try context.tool(named: "WireGen").url,
        arguments: [...],
        inputFiles: sources,
        outputFiles: [generatedSwift, surface],
        publishing: [.init(schema: "io.github.swift-wire.composition-surface/1", file: surface)]
    )
]
```

A consumer looks metadata up by schema and by where to look, never by the producer's identity or by
a path:

```swift
// In the executable's plugin.
let surfaces = try context.publishedMetadata(
    schema: "io.github.swift-wire.composition-surface/1",
    in: .dependencies(of: target)          // or .target(target) for the same target
)
return [
    .buildCommand(
        displayName: "Composing \(target.name)",
        executable: ...,
        arguments: ["--surfaces", surfaces.index.path],
        inputFiles: sources + [surfaces.index],
        outputFiles: [composed]
    )
]
```

`surfaces.index` is a file whose path is known when the plugin plans, before anything else has been
planned or built. SwiftPM writes it once every plugin in the build has planned. It lists each
matching item: the target that published it, the plugin that produced it, and the path of the
metadata file. Declaring the index as an input makes the consuming command depend on every listed
producer's command.

**Why schemas rather than producer identity:**

- **A consumer depends on a format, not on a package.** The generated-names case shows why this
  matters. A plugin reading swift-openapi-generator's name map wants the map, whoever wrote it. With
  schemas, a fork of the generator, or a different generator that adopts the same format, works
  unchanged. Under producer identity, a fork with a different package identity would publish
  nothing the consumer can find.
- **Shared conventions come for free.** Several plugins can publish under one schema, and a
  consumer gets all of them. That's the normal case for composition, where every library in the
  closure publishes the same kind of surface.
- **Versions are in the identifier.** A schema identifier carries its major version
  (`…/1`, `…/2`). A producer can publish both during a transition, and a consumer asks for the
  versions it understands. SwiftPM only matches identifiers as strings and never interprets the
  files, so it doesn't need a versioning model of its own.
- **Collisions are avoided by convention.** Reverse-DNS identifiers, as Uniform Type Identifiers
  use, give each format's owner a namespace without a central registry.

Properties the design should have:

- **Planning doesn't depend on order.** The consumer gets the index path straight away, and SwiftPM
  fills the index in after all plugins have planned. The order of the `plugins:` array therefore
  doesn't matter, the same as today. Making a plugin see only metadata from plugins listed before
  it would be simpler. But it would give the array a meaning it has never had, and listing the
  plugins the wrong way round would fail as "no such metadata", which wouldn't explain itself.
- **Cycles are reported by SwiftPM.** If two plugins consume each other's schemas on the same
  target, or a cycle runs through several targets, SwiftPM reports it and names both plugins and
  both schemas. It shouldn't show up as a build-graph error in generated paths.
- **Zero, one or many matches.** The index can be empty, and a consumer decides what that means.
  Composition expects many publishers across the closure. A consumer of one generator's name map
  on its own target might treat more than one as an error.
- **Contents at build time.** The index and the files it lists exist only once the producers have
  run, so the consuming tool reads them, not the plugin. Metadata is tracked by content like any
  other output. Editing a library rebuilds its metadata, and consumers rebuild only if the metadata
  actually changed.
- **Same behaviour everywhere.** The same answers under `swiftbuild`, `native`, Xcode's plugin host
  and SourceKit-LSP's build. That fixes today's problem of guessed paths behaving differently.
- **No new powers.** A plugin still writes only into its own work directory. The one requirement is
  that a consuming command's sandbox can read the index and the files it lists.

### Applied-plugin introspection

```swift
extension Target {
    /// The build tool plugins this target applies, in manifest order.
    var appliedPlugins: [PluginUsage] { get }   // package identity and plugin name
}
```

This is read-only and available for every target the plugin can already enumerate. With it, a
consuming plugin can tell these cases apart and report each one by name:

- **Doesn't apply the plugin:** "`OrdersAPI` declares services that only its own plugin can build,
  but doesn't apply `WireBuildPlugin`."
- **Applies the plugin but published nothing:** the library has nothing to contribute, which is
  fine.
- **Applies the producer, but nothing publishes a version the consumer reads:** the producer is
  older or newer than the consumer supports. "`OpenAPIGenerator` is applied to `OrdersAPI` but
  publishes no `…name-map/1`. It may predate name maps, or publish only a later version." A
  consumer moving off copied logic can use this to fall back to its copy only while producers catch
  up, and to say why.

It's useful even without published metadata. Generators today work out whether a target is "aware"
of them from indirect signals, such as depending on a particular library product.

### The package-level example, revisited

With both additions, the example from *Motivation* becomes a few lines of logic in the app's
generator:

- Each participating target publishes a file naming its package (`store`) under a
  `…package-wiring/1` schema.
- The aggregator publishes its package under a `…package-aggregator/1` schema.
- The app's tool collects both sets over its dependency closure, and reports every package that has
  a participant but no aggregator.

The aggregator doesn't need to be visible to the app's plugin. The claim travels with the target
that makes it.

## Questions for discussion

- **Scope: direct dependents or the whole closure?** Cargo passes build-script metadata (`links`,
  `DEP_<name>_<key>`) to direct dependents only. Whole-program generators need the transitive
  closure. With direct-only visibility, every intermediate target would have to apply a plugin just
  to re-publish its dependencies' metadata. We lean towards making metadata visible to any target
  whose plugin can already enumerate the producer.
- **Index size in large graphs.** An index that lists the whole closure for every consumer grows
  quadratically across a graph in which many targets consume. Bazel's depsets exist to avoid
  exactly that, by sharing transitive sets rather than flattening them per consumer. At the size of
  typical SwiftPM graphs this probably doesn't matter, but the index format shouldn't rule out
  sharing later.
- **Format: opaque files or structured values?** Files labelled with a schema are the most general
  option, and each format's owner chooses its encoding. A small key–value form, similar to Cargo's,
  would be simpler to use and would allow *plan-time* use. See the next question.
- **Is there a plan-time variant?** Build-time metadata can't change which commands a plugin creates.
  A tool can always produce an empty output, which covers most cases. But this is where the design
  is weakest next to other systems. Bazel providers are available at analysis time, Gradle resolves
  variants at configuration time, and Cargo's metadata reaches dependents before they build. In all
  three, a consumer can decide what to do based on what its dependencies report. A small structured
  plan-time form, in the spirit of providers, looks like the natural follow-on. It would be limited
  to facts known when the producer plans, such as values from its configuration or from manifest
  settings. That ties it to a separate gap: build plugins take no configuration today. We'd rather
  design the build-time form so this can be added later than leave it out of the discussion.
- **Binary targets.** An artifact bundle could carry published metadata next to its binaries. That
  would give binary-only libraries the same support, which re-deriving from source never can.
- **Schema identifiers.** Is a reverse-DNS convention enough, or should SwiftPM validate the
  identifier's shape? Should a consumer be able to ask which plugin published an item, for
  diagnostics only, or is the index's producer column enough? Could a schema identifier optionally
  point to a machine-readable description of the format, so tools could validate metadata? That
  would be a future direction; SwiftPM itself would still treat files as opaque.
- **Stability.** Once a widely used generator publishes a schema, that schema is public API of the
  generator, and it outlives any one release. Is that a commitment generator maintainers would
  make? Their answer probably decides whether the generated-names case is practical.
- **Xcode projects.** For it to work the same everywhere, `XcodeProjectPlugin` would need the same
  API. Separately, in our spikes `XcodeTarget.dependencies` came back empty for a real
  target-to-target dependency, and a dependency package's plugin reported `origin == .root` inside
  Xcode. Both may be bugs worth reporting on their own.

## Alternatives considered

- **Make `pluginGeneratedSources` work across targets.** This would cover generated *sources*. But
  the information a generator needs to pass on usually isn't source, and turning it into source
  first just to parse it again is the re-derivation problem in another form.
- **Let a consumer's plugin generate code into a dependency.** This is the most powerful option, and
  the wrong one. A library is built once for every root that depends on it, which is what keeps
  builds cacheable and predictable. Specialising a dependency for each consumer would break that.
  The pattern this pitch supports is generating code where it belongs and composing at the root.
  Dagger's factories work the same way in Java.
- **Only producer-supplied libraries, no SwiftPM change.** For generated names, this is a real
  alternative, and *Plugins that build on another plugin's output* describes it as one of two
  routes. It doesn't cover composition, where the facts are the result of analysing each library,
  not a function anyone could link. Even for names, it requires every producer to stabilise its
  internals, and it leaves consumers parsing producers' configuration.
- **Keep plugins isolated from each other.** Roslyn chose this for .NET source generators. Its
  cookbook says generators "run *un-ordered*, each generator will see the same input compilation,
  with no access to files created by other source generators." The cost shows up in the .NET
  Community Toolkit's MVVM generator. Its diagnostic MVVMTK0042 recommends declaring
  `[ObservableProperty]` members as partial properties in the author's own source instead of
  generating them from fields, because that "allows other generators and analyzers to correctly see
  the generated property as well". The workaround for isolation is to move the declaration out of
  generated code. The other workarounds are merging generators, splitting projects, or generating
  code against predicted names, which is the transcription problem above. SwiftPM can afford to let
  plugins build on each other where Roslyn couldn't. Plugins run as separate build commands, not
  inside the compiler. The index keeps plugin order irrelevant, so the result is deterministic.
  Cycles are reported rather than prevented by construction. And consumption is opt-in and
  declared, so a plugin that reads nothing pays nothing.
- **Let build plugins read a dependency's compiled interface.** This is how the JVM and .NET pass
  information between modules. Hilt's processor in each module writes marker classes into a
  well-known package, and the app's processor scans the classpath for them. Roslyn generators read
  attributes on referenced assemblies. The Swift equivalent would let a build plugin request a
  dependency's symbol graph, as command plugins already can through `packageManager.getSymbolGraph`.
  It's worth having for some cases, but it doesn't replace metadata. It only sees public and SPI
  declarations. It can't carry facts that aren't declarations, like a name map or a configuration
  value. And it requires the dependency to be compiled first, so it can't work between plugins on
  the same target.
- **Let a consumer analyse its dependencies itself, as Bazel's aspects do.** An aspect runs a
  consumer's analysis over dependencies that never opted in, cached once per target. It removes the
  "forgot to apply the plugin" problem entirely. SwiftPM's re-deriving from source is an informal
  version of this, except that it isn't cached per target, so every consumer repeats the work. A
  real aspect mechanism would be a much larger change to SwiftPM than this pitch. Applied-plugin
  introspection is the modest alternative: it doesn't remove the opt-in, it makes a missing one
  diagnosable.
- **Apply a plugin automatically to dependents.** Depending on a library product would also apply
  its plugin. It saves a manifest line but hides part of the build. Applied-plugin introspection
  turns the forgotten plugin into a clear error instead.
- **Keep re-deriving from source.** This works for source dependencies and is what generators do
  today. The cost is a second implementation of the analysis, witness symbols to detect drift, and
  no support for libraries shipped without sources.

## Prior art

These are summaries of how each system works, written from the authors' understanding rather than a
fresh survey. Corrections are welcome.

### Passing information between targets

| | How data is passed | Keyed by | Reach | Plan time? | Producer must opt in? |
|---|---|---|---|---|---|
| Cargo | String key–value pairs | Producer (`links`) | Direct dependents | Yes | Yes |
| Bazel | Typed providers, plus files | Format (provider symbol) | Whole closure (depsets) | Yes | No, with aspects |
| Gradle | Artifacts with attributes | Format (attributes, with matching rules) | Resolved graph | Yes | Yes |
| Hilt, Roslyn | Compiled marker code or attributes | Package or attribute convention | Whole classpath or references | Yes | Yes |
| Rust `inventory`, `linkme` | Linker sections | Type | Whole program | No: run time | Yes |
| Go | Generated code committed | n/a | n/a | n/a | n/a |
| Rollup, Vite | Module `meta` | Producer, by convention | Whole program | Yes | Yes |
| **This pitch** | Files, found through an index | Format (schema) | Whole closure, or same target | No (open question) | Yes, and a missing one is detectable |

- **Cargo:** a build script with `links` emits `cargo::metadata=KEY=VALUE` (the `cargo::` form
  needs Rust 1.77; older scripts write `cargo:KEY=VALUE`). The values reach the build scripts of direct dependents as
  `DEP_<LINKS>_<KEY>` environment variables. That's enough to say where a native library is, but
  not enough for whole-program generation. For cross-crate registration, Rust usually skips the
  build step and discovers at run time (`inventory`, `linkme`).
- **Bazel:** providers are typed values a rule returns to the rules that depend on it, identified by
  the symbol that declares them rather than by the rule that returns them. Many rules return
  `CcInfo`. That is the model this pitch's schemas follow, with real types. Depsets carry
  transitive data without flattening it for every consumer. Providers exist at analysis time, so a
  consumer can choose its actions based on them. Aspects let a consumer analyse dependencies that
  never opted in.
- **Gradle:** a project publishes variants of its outputs, tagged with attributes. A consumer
  requests an artifact by attribute, and resolution picks the matching variant. Attributes can
  declare compatibility and tie-breaking rules, which is the general form of this pitch's
  versioned schema identifiers.
- **Hilt and Roslyn:** both pass information as compiled code. Hilt's design overview says each
  `@InstallIn` module or entry point "generates a small metadata class in a defined package", which
  is "inspected when processing `@HiltAndroidApp`". The generator finds them in the transitive
  classpath. The package is `hilt_aggregated_deps` in Dagger's source; the documentation doesn't
  name it.
  Roslyn generators read attributes on referenced assemblies. Both depend on a generator being able
  to inspect compiled dependencies, which Swift build plugins can't.
- **Go:** `go generate` isn't part of the build. Generated code is committed, and Google's Wire, a
  dependency injection generator for Go, works that way. It is the committed-manifest approach,
  adopted across the whole ecosystem.
- **Rollup and Vite:** a bundler sees the whole program by design. Plugins attach `meta` to modules
  for other plugins to read, namespaced by plugin name purely by convention. That is the
  producer-identity model this pitch moved away from.

The systems that key metadata by **format**, Bazel and Gradle, are the ones that handle forks,
shared conventions and versioning. The systems that key it by **producer**, Cargo and Rollup's
convention, handle none of them.

### Generators that build on each other

How an ecosystem lets one generator build on another depends on whether the second one needs the
first one's files, its names, or its types.

1. **A shared naming library.** protoc plugins share `protogen`, and GraphQL Code Generator's
   plugins share a naming function. This is the usual answer for names, and it works best when
   every naming input is in the shared input.
2. **A shared parsed model.** protoc doesn't pass one plugin's output to another. Every plugin
   receives the same `CodeGeneratorRequest` of parsed descriptors. In Bazel, `proto_library`
   publishes a descriptor set through `ProtoInfo`, and each language's rules generate from that.
3. **Compiling in rounds.** javac runs annotation processors in rounds: generated sources are
   compiled, and processors run again on the new types. A processor learns another's names from
   real types, and defers what it can't resolve yet. Dagger refers to AutoValue's generated classes
   this way. KSP has the same multiple-round model. This is the most robust model for names, and it
   relies on the compiler being in the loop.
4. **Lazy references in a task graph.** Gradle wires one task's output as another's input through a
   provider resolved later, and works out the dependency from that wiring. Bazel rules consume
   their dependencies' providers. This solves ordering and paths, and it is what this pitch's index
   gives SwiftPM.
5. **Insertion points.** protoc lets a plugin insert code into another plugin's output at marked
   points, and plugins run in command-line order. Maven orders plugin executions within a phase by
   declaration. Both depend on order, which this pitch avoids.
6. **Isolation.** Roslyn's source generators can't see each other's output. Swift macros see syntax,
   not other expansions or types. See *Alternatives considered*.

Build plugins never see compiled types, so rounds (pattern 3) are out of reach for SwiftPM. This
pitch supplies pattern 4, which every task-graph system has and SwiftPM lacks. It also makes a
published result possible alongside pattern 1, rather than in place of it.
