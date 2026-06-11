# Research: sources/llvm-project/clang/test/CodeGen/2002-08-02-UnionTest.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2002-08-02-UnionTest.c`
Purpose: regression for union return values being wrongly promoted to registers. Important symbols are `union X`, `foo()` returning pointer-filled union, and `printf("0x%p", test.B);`; integration role is ABI correctness for small unions.
