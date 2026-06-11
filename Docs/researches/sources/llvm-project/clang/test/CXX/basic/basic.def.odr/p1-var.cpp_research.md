# Research: sources/llvm-project/clang/test/CXX/basic/basic.def.odr/p1-var.cpp

Source group: `group-005089-49075b1311fd`
Grouped report: `Docs/researches/groups/group-005089-49075b1311fd_research.md`

## `sources/llvm-project/clang/test/CXX/basic/basic.def.odr/p1-var.cpp`
Purpose: semantic regression test for ODR variable redefinition rules. Important symbols: globals `i`, `j`, `k`, `l`; `-verify` notes ensure duplicate definitions diagnose exactly once. Dependencies/integration: parser/Sema diagnostic behavior only. Risks/study notes: the “don’t emit diagnostic twice” case on `l` is the most targeted behavior.
