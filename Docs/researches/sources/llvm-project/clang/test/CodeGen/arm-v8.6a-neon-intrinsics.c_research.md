# Research: sources/llvm-project/clang/test/CodeGen/arm-v8.6a-neon-intrinsics.c

Source group: `group-005749-4af066952a2d`
Grouped report: `Docs/researches/groups/group-005749-4af066952a2d_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-v8.6a-neon-intrinsics.c`
Purpose: verifies Armv8.6-A/i8mm-era matrix and mixed signedness dot-product intrinsics from `<arm_neon.h>`. `vmmlaq_*` map to `smmla`/`ummla`, `vusmmlaq_s32` maps to `usmmla`, and the `vusdot*`/`vsudot*` lane variants show lane replication before `llvm.arm.neon.usdot`.

Dependencies/integration: configured with `-target-feature +neon +fullfp16 +i8mm`; requires `arm-registered-target`. Study note: the key integration point is mixed signed/unsigned operand ordering, especially for `vsudot*`, where the check deliberately confirms operand reversal at the LLVM intrinsic boundary.
