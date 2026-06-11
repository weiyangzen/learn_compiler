# Research: sources/llvm-project/clang/test/CodeGen/arm-bf16-params-returns.c

Source group: `group-005739-cf67c06400b0`
Grouped report: `Docs/researches/groups/group-005739-cf67c06400b0_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-bf16-params-returns.c`
Purpose: checks how bf16 scalars and bf16x4 vectors are passed and returned under AAPCS hardfp, softfp, AArch64, and a no-NEON AArch64 variant. Key coverage is that `__bf16` stays `bfloat`, but `bfloat16x4_t` is coerced to `<2 x i32>` on ARM softfp and remains `<4 x bfloat>` where the ABI permits it. This is an ABI contract test tied to `<arm_neon.h>` and target feature gating; risk is frontend/backend disagreement on legal IR types versus calling convention coercions.
