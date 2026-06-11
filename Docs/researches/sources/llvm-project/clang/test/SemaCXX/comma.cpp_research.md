# Research: sources/llvm-project/clang/test/SemaCXX/comma.cpp

Source group: `group-006064-e189ba78c6a0`
Grouped report: `Docs/researches/groups/group-006064-e189ba78c6a0_research.md`

## `sources/llvm-project/clang/test/SemaCXX/comma.cpp`
Purpose: regression for comma-operator value category preservation when binding references. Important symbols: `f`, `g`, `a`, `b`. Dependencies/config: expected no diagnostics. Integration role: ensures `(void(), expr)` can still bind to function and array references. Risks/study notes: tiny but catches subtle expression-category regressions.
