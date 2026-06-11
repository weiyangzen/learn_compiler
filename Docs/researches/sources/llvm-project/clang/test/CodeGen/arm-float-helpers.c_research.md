# Research: sources/llvm-project/clang/test/CodeGen/arm-float-helpers.c

Source group: `group-005739-cf67c06400b0`
Grouped report: `Docs/researches/groups/group-005739-cf67c06400b0_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-float-helpers.c`
Purpose: asserts Clang emits ordinary FP IR operations and conversions, not direct `__aeabi_*` calls, even on soft-float-sensitive ARM targets. It covers arithmetic, comparisons, and scalar casts for `float`/`double`, leaving helper-libcall insertion and required base-AAPCS calling convention to LLVM later. Risk is frontend hardcoding runtime helpers or emitting them with the wrong ABI.
