# Research: sources/llvm-project/clang/test/CodeGen/2007-10-02-VolatileArray.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2007-10-02-VolatileArray.c`
Purpose: checks stores through `volatile int *` stay volatile in IR. Key code is `p[0] = 0;`.
