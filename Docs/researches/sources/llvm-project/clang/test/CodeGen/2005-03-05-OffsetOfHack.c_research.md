# Research: sources/llvm-project/clang/test/CodeGen/2005-03-05-OffsetOfHack.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2005-03-05-OffsetOfHack.c`
Purpose: checks offset-of style pointer arithmetic in array bounds compiles. Important symbols are zero-length array field `field[0]`, macro `OFFS`, and `int foo[OFFS];`; study note is this is pre-`offsetof` hack coverage.
