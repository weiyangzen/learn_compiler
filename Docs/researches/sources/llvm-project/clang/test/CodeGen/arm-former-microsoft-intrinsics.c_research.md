# Research: sources/llvm-project/clang/test/CodeGen/arm-former-microsoft-intrinsics.c

Source group: `group-005739-cf67c06400b0`
Grouped report: `Docs/researches/groups/group-005739-cf67c06400b0_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-former-microsoft-intrinsics.c`
Purpose: positive lowering test for those same former Microsoft spellings once `<arm_acle.h>` is included. The key mappings are to `llvm.arm.dmb/dsb/isb` and `llvm.arm.hint` with the correct hint immediates for `yield/wfe/wfi/sev/sevl`. Study note: this file documents the compatibility alias layer, not distinct hardware semantics.
