# Research: sources/llvm-project/clang/test/CodeGen/2007-09-28-PackedUnionMember.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2007-09-28-PackedUnionMember.c`
Purpose: smoke test for packed struct containing nested union and partially initialized locals. Important symbols are `struct H`, `events[]`, `hndlr`, `bork(hndlr, events);`; risk is packed union layout/init.
