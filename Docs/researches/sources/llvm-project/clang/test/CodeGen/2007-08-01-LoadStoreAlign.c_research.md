# Research: sources/llvm-project/clang/test/CodeGen/2007-08-01-LoadStoreAlign.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2007-08-01-LoadStoreAlign.c`
Purpose: verifies packed struct field loads/stores use `align 1`. Important symbols are packed `struct p`, globals `t` and `u`, and accesses to `.b`; integration is alignment-sensitive memory ops.
