# Research: sources/llvm-project/clang/include/clang/DependencyScanning/DependencyGraph.h

Source group: `group-004799-2b9fe78073d2`
Grouped report: `Docs/researches/groups/group-004799-2b9fe78073d2_research.md`

## `sources/llvm-project/clang/include/clang/DependencyScanning/DependencyGraph.h`
Purpose: shared data model for dependency scanning outputs. Important symbols: `PrebuiltModuleDep`, `ModuleID`, `P1689ModuleInfo`, `ModuleDeps`, `Command`, `ModuleDepsGraph`, `TranslationUnitDeps`, plus `DenseMapInfo`/hash support for `ModuleID`. Dependencies: Clang module/frontend invocation types, LLVM containers/function refs, `CowCompilerInvocation` through stored variants. Integration role: carries both modular graph structure and command-line/build reproduction data between scanning, controllers, and consumers. Risks/study notes: `ModuleDeps::BuildInfo` is lazily materialized via a variant and `getBuildArguments`; `ModuleID` equality includes `ContextHash`, so same-named modules can intentionally exist as distinct build nodes.
