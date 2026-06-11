# Research: sources/llvm-project/clang/test/CodeGen/2007-04-24-VolatileStructCopy.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2007-04-24-VolatileStructCopy.c`
Purpose: verifies copying into a `volatile struct foo *` becomes `llvm.memcpy`. Key function is `copy(volatile struct foo *p, struct foo *q)`.
