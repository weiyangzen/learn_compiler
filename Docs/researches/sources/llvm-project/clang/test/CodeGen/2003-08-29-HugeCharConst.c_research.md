# Research: sources/llvm-project/clang/test/CodeGen/2003-08-29-HugeCharConst.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2003-08-29-HugeCharConst.c`
Purpose: smoke test for string literal containing high-bit bytes. Key code initializes `unsigned char int_latin1[] = "f\200\372b\200\343\200\340";`; risk is correct byte emission.
