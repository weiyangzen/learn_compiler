# Research: sources/llvm-project/clang/test/CodeGen/arm-v8.1a-neon-intrinsics.c

Source group: `group-005749-4af066952a2d`
Grouped report: `Docs/researches/groups/group-005749-4af066952a2d_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-v8.1a-neon-intrinsics.c`
Purpose: verifies ARMv8.1-A NEON `vqrdmlah*` and `vqrdmlsh*` intrinsics from `<arm_neon.h>` lower to the correct LLVM intrinsics on both 32-bit ARM and AArch64. The visible functions cover scalar-width and quad-width forms plus lane variants, and the checks show the expected lane extraction via `shufflevector` before the intrinsic call.

Dependencies/integration: requires both `arm-registered-target` and `aarch64-registered-target`, and runs `opt` passes to canonicalize IR before checking. Risk/study note: these tests are sensitive to ABI coercions and canonical bitcasts, so they document not just intrinsic selection (`llvm.arm.neon.*` vs `llvm.aarch64.neon.*`) but also the expected IR normalization shape.
