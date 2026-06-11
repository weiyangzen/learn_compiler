# Research: sources/llvm-project/clang/test/CodeGen/2007-02-04-AddrLValue-2.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2007-02-04-AddrLValue-2.c`
Purpose: regression for constant pointer-to-subobject formed from integer literal base. Key symbol is `struct S *const p = &((struct T * const) (0x4000))->t;`; integration is constant address calculation.
