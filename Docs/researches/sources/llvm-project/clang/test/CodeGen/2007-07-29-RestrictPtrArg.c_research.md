# Research: sources/llvm-project/clang/test/CodeGen/2007-07-29-RestrictPtrArg.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2007-07-29-RestrictPtrArg.c`
Purpose: checks `restrict` pointer params become `noalias`. Key function is `foo(int * __restrict myptr1, int * myptr2)`.
