# Research: sources/llvm-project/clang/test/CodeGen/2007-04-17-ZeroSizeBitFields.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2007-04-17-ZeroSizeBitFields.c`
Purpose: regression for zero-width bitfields inside non-empty structs. Key symbol is `struct Z { int a:1; int :0; int c:1; } z;`; integration is layout only.
