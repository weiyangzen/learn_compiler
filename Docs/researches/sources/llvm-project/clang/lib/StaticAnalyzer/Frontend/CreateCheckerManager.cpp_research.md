# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Frontend/CreateCheckerManager.cpp

Source group: `group-005006-8ec6955c74f9`
Grouped report: `Docs/researches/groups/group-005006-8ec6955c74f9_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Frontend/CreateCheckerManager.cpp`
Purpose: defines `CheckerManager` constructors/destructor that depend on frontend registry machinery. Important symbols: two `CheckerManager` constructors, one full frontend form that also initializes enabled checkers, and one lighter form used for help/introspection. Dependencies/integration: uses `CheckerRegistry` and owned `CheckerRegistryData`; this file exists outside `Core` because registry code lives in frontend. Risks/study notes: only the AST-context-aware constructor calls `initializeManager`, so the lighter constructor builds registry state without instantiating checker callbacks.
