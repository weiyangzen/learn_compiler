# Research: sources/llvm-project/clang/test/CodeGen/2003-11-20-UnionBitfield.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2003-11-20-UnionBitfield.c`
Purpose: compile-only regression for stack-allocated struct with bitfield assignment. Key symbol is `struct printf_spec spec; spec.minus_flag = 1;`; risk is local bitfield lowering.
