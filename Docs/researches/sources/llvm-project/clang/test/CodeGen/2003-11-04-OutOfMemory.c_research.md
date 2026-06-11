# Research: sources/llvm-project/clang/test/CodeGen/2003-11-04-OutOfMemory.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2003-11-04-OutOfMemory.c`
Purpose: compile-only regression for large constant expression in `switch` case. Key code is `case ((long)(~0UL>>1))`; integration role is folding/constant typing.
