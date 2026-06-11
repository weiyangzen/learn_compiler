# Research: sources/llvm-project/clang/test/CodeGen/2005-03-06-OffsetOfStructCrash.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2005-03-06-OffsetOfStructCrash.c`
Purpose: regression for taking the address and integer cast of a field from a null-based pointer expression. Key functions `test1` and `test2`; risk is null-based constant GEP emission.
