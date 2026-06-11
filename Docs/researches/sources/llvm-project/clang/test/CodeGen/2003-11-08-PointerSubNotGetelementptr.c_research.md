# Research: sources/llvm-project/clang/test/CodeGen/2003-11-08-PointerSubNotGetelementptr.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2003-11-08-PointerSubNotGetelementptr.c`
Purpose: checks pointer subtraction by constant is emitted as GEP. Key functions are `test(char* C) { return C-1; }` and `test2(int* I)`; integration is pointer arithmetic canonicalization.
