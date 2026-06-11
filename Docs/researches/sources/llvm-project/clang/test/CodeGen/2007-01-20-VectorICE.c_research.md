# Research: sources/llvm-project/clang/test/CodeGen/2007-01-20-VectorICE.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2007-01-20-VectorICE.c`
Purpose: compile-only regression for conditional expression between vector casts under strict vector conversions. Important symbols are `__v2di`, `__v4si`, and ternary `(__v4si)bar() : (__v4si)bar()`; risk is vector cast ICE.
