# Research: sources/llvm-project/clang/include/clang/StaticAnalyzer/Frontend/CheckerRegistry.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Frontend/CheckerRegistry.h`
- Declares the frontend-side checker registry that collects available checkers, packages, dependencies, and option metadata before populating a `CheckerManager`.
- Important APIs: `addChecker`, `addDependency`, `addWeakDependency`, `addCheckerOption`, `addPackage`, `initializeRegistry`, `initializeManager`, and `validateCheckerOptions`; templated `addChecker<T>` routes through `initializeManager<CheckerManager, T>`.
- Integration/risk: this is the plugin boundary. The header documents required plugin exports and version string rules; dependency ordering matters because enabled checkers are preserved in insertion order.
