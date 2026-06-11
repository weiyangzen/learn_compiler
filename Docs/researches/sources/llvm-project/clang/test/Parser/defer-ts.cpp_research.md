# Research: sources/llvm-project/clang/test/Parser/defer-ts.cpp

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/defer-ts.cpp`
- Purpose: confirms `_Defer` is not recognized in C++ even with `-fdefer-ts`.
- Key details: a single `_Defer {}` use must diagnose as undeclared identifier under C++20.
- Integration/risk/study notes: feature isolation test between C and C++ parsers.
