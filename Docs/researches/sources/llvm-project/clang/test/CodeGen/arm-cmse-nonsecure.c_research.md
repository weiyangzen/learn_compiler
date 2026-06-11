# Research: sources/llvm-project/clang/test/CodeGen/arm-cmse-nonsecure.c

Source group: `group-005739-cf67c06400b0`
Grouped report: `Docs/researches/groups/group-005739-cf67c06400b0_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-cmse-nonsecure.c`
Purpose: exercises `<arm_cmse.h>` helper APIs in a non-secure build. `cmse_TT` and `cmse_TTT` are expected to lower to `llvm.arm.cmse.tt`/`ttt`, while `tta`/`ttat` must not appear; higher-level helpers like `cmse_check_address_range` and `cmse_check_pointed_object` reuse the same primitive set. Risk is mode confusion between secure and non-secure header expansions.
