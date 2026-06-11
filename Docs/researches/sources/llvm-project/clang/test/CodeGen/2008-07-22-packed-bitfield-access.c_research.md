# Research: sources/llvm-project/clang/test/CodeGen/2008-07-22-packed-bitfield-access.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2008-07-22-packed-bitfield-access.c`
Purpose: compile-only regression for access to a packed 32-bit bitfield after a 16-bit field. Key local struct `foo` and assignment `x.b = 0x56789abcL`; risk is packed load/store width.
