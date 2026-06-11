# Research: sources/llvm-project/clang/test/CodeGen/2008-01-21-PackedStructField.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2008-01-21-PackedStructField.c`
Purpose: regression for packed fields inside structs and in locals. Important symbols are `struct X`, `struct S2504`, global `x`, and `arg.f = i;`; risk is field alignment lowering.
