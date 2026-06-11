# Research: sources/llvm-project/clang/test/SemaCXX/attr-optnone.cpp

Source group: `group-006063-8554e8880875`
Grouped report: `Docs/researches/groups/group-006063-8554e8880875_research.md`

## `sources/llvm-project/clang/test/SemaCXX/attr-optnone.cpp`
Purpose: verify `optnone` conflicts with `always_inline`, `minsize`, and `__forceinline`, including redeclaration order and alternate attribute spellings. Integration role is attribute merging/conflict diagnostics; risk is cross-declaration consistency for optimization-affecting attributes.
