# Research: sources/llvm-project/clang/test/SemaCXX/warn-inline-namespace-reopened-twice.cpp

Source group: `group-006082-5406baa9b008`
Grouped report: `Docs/researches/groups/group-006082-5406baa9b008_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-inline-namespace-reopened-twice.cpp`
Purpose: regression test that repeated non-inline reopenings of an inline namespace each diagnose correctly. It is minimal but valuable for ensuring the “previous definition” note remains stable across multiple redeclarations.
