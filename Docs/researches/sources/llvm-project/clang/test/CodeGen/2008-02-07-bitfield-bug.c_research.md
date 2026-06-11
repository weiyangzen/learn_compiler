# Research: sources/llvm-project/clang/test/CodeGen/2008-02-07-bitfield-bug.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2008-02-07-bitfield-bug.c`
Purpose: regression for bitfield following a 3-byte char array. Key symbol is `struct test { char a[3]; unsigned char b:1; }; t->b = 1;`; integration is offset computation.
