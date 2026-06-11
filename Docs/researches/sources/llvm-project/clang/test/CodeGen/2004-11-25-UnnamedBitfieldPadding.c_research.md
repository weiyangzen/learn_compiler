# Research: sources/llvm-project/clang/test/CodeGen/2004-11-25-UnnamedBitfieldPadding.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2004-11-25-UnnamedBitfieldPadding.c`
Purpose: regression for unnamed bitfield padding in struct layout. Important symbol is `addr_diff_vec_flags` with `unsigned : 1;`; integration is type size/alignment.
