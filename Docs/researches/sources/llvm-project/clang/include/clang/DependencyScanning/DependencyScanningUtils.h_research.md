# Research: sources/llvm-project/clang/include/clang/DependencyScanning/DependencyScanningUtils.h

Source group: `group-004800-93771277d7f9`
Grouped report: `Docs/researches/groups/group-004800-93771277d7f9_research.md`

## `sources/llvm-project/clang/include/clang/DependencyScanning/DependencyScanningUtils.h`
- Purpose: helper types for consuming dependency-scan output and for supplying module output path lookups to dependency actions.
- Important symbols: `FullDependencyConsumer` accumulates file deps, prebuilt/module deps, direct module deps, visible modules, build commands, context hash, and C++20 module names; `takeTranslationUnitDeps()` is the handoff point. `CallbackActionController` implements `DependencyActionController` with a callback-backed `lookupModuleOutput`.
- Dependencies/integration: depends on `DependencyConsumer`, `DependencyScannerImpl`, `DependencyScanningWorker`, `ModuleDepCollector`; intended as glue for higher-level scan orchestration.
- Risks: `CallbackActionController` intentionally hard-fails through `llvm::report_fatal_error` if module output lookup is unexpectedly absent; `FullDependencyConsumer` stores `AlreadySeen` by reference, so caller lifetime matters.
- Study notes: useful entry point for understanding how scan callbacks become a concrete `TranslationUnitDeps` object.
