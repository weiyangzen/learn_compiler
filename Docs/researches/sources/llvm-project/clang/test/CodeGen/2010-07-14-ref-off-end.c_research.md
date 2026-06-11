# Research: sources/llvm-project/clang/test/CodeGen/2010-07-14-ref-off-end.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2010-07-14-ref-off-end.c`
Purpose: regression for bitfield/byte extraction off array element without off-by-one GEPs. Important symbols are `struct T`, stack array `s[1]`, function `f`, and runtime main check.
