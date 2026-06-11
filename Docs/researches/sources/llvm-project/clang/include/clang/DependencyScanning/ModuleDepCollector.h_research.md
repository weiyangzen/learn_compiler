# Research: sources/llvm-project/clang/include/clang/DependencyScanning/ModuleDepCollector.h

Source group: `group-004800-93771277d7f9`
Grouped report: `Docs/researches/groups/group-004800-93771277d7f9_research.md`

## `sources/llvm-project/clang/include/clang/DependencyScanning/ModuleDepCollector.h`
- Purpose: declares the main collector for modular and non-modular dependencies discovered while scanning a translation unit.
- Important symbols: `PrebuiltModuleASTAttrs` stores stable-dir/VFS metadata for prebuilt modules; `ModuleDepCollector` extends `DependencyCollector` and exposes `run`, `attachToPreprocessor`, `attachToASTReader`, `applyDiscoveredDependencies`; internal state includes `FileDeps`, `ModularDeps`, `DirectPrebuiltModularDeps`, `DirectImports`, `VisibleModules`, `CommonInvocation`, and P1689 std-module metadata.
- Dependencies/integration: tightly connected to `CompilerInstance`, `CompilerInvocation`, `ASTReader`, `HeaderSearch`, `PPCallbacks`, `DependencyScanningService`, and module graph types from `DependencyGraph.h`.
- Risks: many parallel maps/sets must stay consistent (`ModularDeps`, `ModuleDepsByID`, direct/transitive dependency sets); stable-directory heuristics can affect whether prebuilt modules are treated as relocatable/safe.
- Study notes: this header is the core dependency-graph API surface; read it alongside `DependencyConsumer` and `DependencyActionController` to understand how discovered deps become explicit-build invocations.
