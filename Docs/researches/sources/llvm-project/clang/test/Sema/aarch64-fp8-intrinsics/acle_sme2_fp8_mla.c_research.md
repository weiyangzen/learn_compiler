# Research: sources/llvm-project/clang/test/Sema/aarch64-fp8-intrinsics/acle_sme2_fp8_mla.c

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-fp8-intrinsics/acle_sme2_fp8_mla.c`
Purpose: feature-gating test for SME FP8 `svmla*` ZA builtins. Important symbols are the `svmla_lane_*`, `svmla_*`, and `svmla_single_*` families for 16-bit and 32-bit accumulation shapes, all inside a streaming `__arm_inout("za")` function. Role: ensures `sme-f8f16` and `sme-f8f32` are checked separately and attached to the correct builtin names.
