# Research: sources/llvm-project/clang/lib/DependencyScanning/DependencyScanningUtils.cpp

Source group: `group-004898-e826acc9f9c2`
Grouped report: `Docs/researches/groups/group-004898-e826acc9f9c2_research.md`

## `sources/llvm-project/clang/lib/DependencyScanning/DependencyScanningUtils.cpp`
- Purpose: Small utility implementations for dependency consumer/controller support.
- Important symbols/config: `FullDependencyConsumer::takeTranslationUnitDeps()` moves accumulated TU/module dependency state into a `TranslationUnitDeps`; `CallbackActionController::~CallbackActionController()` is an out-of-line virtual destructor anchor.
- Dependencies: Depends on data structures declared in `DependencyScanningUtils.h`.
- Integration role: Finalizes collected dependency data into the public result object consumed by higher-level clients.
- Risks: `takeTranslationUnitDeps()` drops already-seen modules from `ModuleGraph`, so callers must understand the distinction between direct deps and deduplicated graph entries.
- Study notes: The move-heavy implementation shows this class is intended for one-shot consumption.
