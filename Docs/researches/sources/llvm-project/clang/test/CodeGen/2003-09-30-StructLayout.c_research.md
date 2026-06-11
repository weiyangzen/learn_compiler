# Research: sources/llvm-project/clang/test/CodeGen/2003-09-30-StructLayout.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2003-09-30-StructLayout.c`
Purpose: simple enum-containing struct layout regression. Key symbol is `struct St` with `unsigned char`, enums, and `float`; integration role is correct field offsets used by `A->D = ENUM_VAL;`.
