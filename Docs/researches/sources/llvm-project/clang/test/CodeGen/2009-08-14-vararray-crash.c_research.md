# Research: sources/llvm-project/clang/test/CodeGen/2009-08-14-vararray-crash.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2009-08-14-vararray-crash.c`
Purpose: regression for nested typedefs of VLAs and dereferencing a pointer to them. Important symbols are `typedef unsigned char imgrow[rb]; typedef imgrow img[rb]; const img *br; (*br)[y];`.
