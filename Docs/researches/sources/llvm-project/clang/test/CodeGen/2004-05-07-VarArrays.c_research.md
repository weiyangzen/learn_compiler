# Research: sources/llvm-project/clang/test/CodeGen/2004-05-07-VarArrays.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2004-05-07-VarArrays.c`
Purpose: smoke test for VLA parameter types. Key function is `foo(int len, char arr[][len], int X)` returning `arr[X][0]`; integration is VLA type lowering in function signatures.
