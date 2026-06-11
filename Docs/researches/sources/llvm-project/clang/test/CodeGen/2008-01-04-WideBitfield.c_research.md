# Research: sources/llvm-project/clang/test/CodeGen/2008-01-04-WideBitfield.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2008-01-04-WideBitfield.c`
Purpose: regression for 64-bit-wide bitfield packed after a 4-bit field. Important symbol is packed global `x` and accessor `return x.a;`; integration is wide-bitfield load extraction.
