# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Core/CommonBugCategories.cpp

Source group: `group-005001-55d3295de755`
Grouped report: `Docs/researches/groups/group-005001-55d3295de755_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/CommonBugCategories.cpp`
- Purpose: defines shared category strings for bug reports.
- Important symbols: constants in `clang::ento::categories`, e.g. `LogicError`, `MemoryError`, `UnixAPI`, `SecurityError`, `CXXObjectLifecycle`.
- Dependencies: only `CommonBugCategories.h`.
- Integration role: centralizes category labels so checkers can reuse stable strings.
- Risks: category strings are part of user-visible diagnostics; renames can affect tooling/tests.
- Study notes: purely data, but relevant for report taxonomy consistency.
