# Research: sources/llvm-project/clang/test/CodeGen/2003-08-29-StructLayoutBug.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2003-08-29-StructLayoutBug.c`
Purpose: layout regression for bitfield/array/bitfield ordering in a struct. Key symbol is `struct foo { unsigned int I:1; unsigned char J[1]; unsigned int K:1; };`; integration is type layout only.
