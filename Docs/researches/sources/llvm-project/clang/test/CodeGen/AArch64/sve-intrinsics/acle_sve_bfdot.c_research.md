# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_bfdot.c

Source group: `group-005123-5a57d913b326`
Grouped report: `Docs/researches/groups/group-005123-5a57d913b326_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_bfdot.c`
Purpose: Tests BF16 dot-product ACLE builtins lowering to `@llvm.aarch64.sve.bfdot` and `.lane.v2` intrinsics.  
Important symbols/config: requires both `+sve` and `+bf16`; `MODE_ATTR` allows SME streaming build too; covers plain vector form, lane-selected form with constants `0` and `3`, and `_n_` scalar-broadcast form using BF16 splat IR.  
Dependencies/integration: depends on BF16 type support in `<arm_sve.h>`, Clang’s lane-immediate checking, and LLVM BF16 SVE intrinsic definitions.  
Risks/study notes: lane coverage samples legal extremes but not invalid lanes; good reference for how BF16 scalar operands appear as `bfloat` in IR.
