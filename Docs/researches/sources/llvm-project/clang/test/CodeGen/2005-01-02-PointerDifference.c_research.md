# Research: sources/llvm-project/clang/test/CodeGen/2005-01-02-PointerDifference.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2005-01-02-PointerDifference.c`
Purpose: checks pointer difference lowers to exact signed division by element size. Key check is `sdiv exact`; function is `Diff(int *P, int *Q)`.
