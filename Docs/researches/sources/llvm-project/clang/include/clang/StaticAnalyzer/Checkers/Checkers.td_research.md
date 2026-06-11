# Research: sources/llvm-project/clang/include/clang/StaticAnalyzer/Checkers/Checkers.td

Source group: `group-004814-1e82db14ed22`
Grouped report: `Docs/researches/groups/group-004814-1e82db14ed22_research.md`

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Checkers/Checkers.td`
- Purpose: TableGen manifest for static analyzer packages and checker frontends. It defines checker names, package hierarchy, help text, documentation status, hidden/modeling status, dependencies, weak dependencies, and per-checker/package command-line options.
- Important symbols/configuration: `Package`, `Checker`, `ParentPackage`, `Dependencies`, `WeakDependencies`, `CheckerOptions`, `PackageOptions`, `Documentation`, `Hidden`. Notable package trees include `alpha`, `optin`, `core`, `unix`, `cplusplus`, `security`, `osx`, `apiModeling`, `debug`, `taint`, `webkit`, `fuchsia`, `llvm`.
- Integration role: This feeds generated artifacts such as `Checkers.inc`, which `AnalyzerOptions::getRegisteredCheckers()` / `getRegisteredPackages()` consume. It is also the source of checker option metadata exposed through `-analyzer-config`.
- Dependencies: Explicit checker dependency graph is encoded here, e.g. `DynamicTypeChecker -> DynamicTypePropagation`, `MallocChecker -> DynamicMemoryModeling`, `GenericTaintChecker -> TaintPropagationChecker`, `DebugIteratorModeling -> {DebugContainerModeling, IteratorModeling}`. Hidden modeling checkers underpin many diagnostic checkers.
- Risks: Ordering comments matter (`StreamChecker` must appear before `StdCLibraryFunctionsChecker`); mis-declared dependencies or option defaults change analyzer behavior globally. Hidden/modeling checkers being always-on or dependency-enabled makes silent behavior shifts easy.
- Study notes: Read this as the analyzer’s public registry and option schema, not implementation. Pay attention to which checkers are `Hidden`, `NotDocumented`, `InAlpha`, or `WeakDependencies`, because those determine enablement semantics and whether a checker is diagnostic vs modeling.
