# Research: sources/llvm-project/clang/test/CodeGen/2007-04-05-PackedBitFields.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2007-04-05-PackedBitFields.c`
Purpose: similar packed-bitfield layout regression with scalar first and bitfields after. Key code writes `e1.k = 5;`; risk is packed storage unit math.
