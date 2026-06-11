# Research: sources/llvm-project/clang/test/CodeGen/arm-cc.c

Source group: `group-005739-cf67c06400b0`
Grouped report: `Docs/researches/groups/group-005739-cf67c06400b0_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-cc.c`
Purpose: exercises default calling convention selection across Darwin/Linux, APCS/AAPCS, and bare-metal AAPCS-VFP. The only code path is `f()` calling `g()`, but checks distinguish `arm_apcscc`, `arm_aapcscc`, and default CC depending on target triple and ABI. Risk is target-specific CC defaults drifting, which would break binary compatibility at call boundaries.
