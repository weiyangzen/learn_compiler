# Research: sources/llvm-project/clang/test/CodeGen/2008-07-22-bitfield-init-after-zero-len-array.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2008-07-22-bitfield-init-after-zero-len-array.c`
Purpose: regression for initializing a bitfield after a zero-length array member. Important symbol is global `yv7`; check inspects explicit LLVM aggregate layout with trailing zeroed padding.
