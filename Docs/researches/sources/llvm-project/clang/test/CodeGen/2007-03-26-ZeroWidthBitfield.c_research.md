# Research: sources/llvm-project/clang/test/CodeGen/2007-03-26-ZeroWidthBitfield.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2007-03-26-ZeroWidthBitfield.c`
Purpose: compile-only test for a struct containing only a zero-width bitfield. Key symbol is `struct Z { int :0; } z;`; risk is zero-sized/align-only layout.
