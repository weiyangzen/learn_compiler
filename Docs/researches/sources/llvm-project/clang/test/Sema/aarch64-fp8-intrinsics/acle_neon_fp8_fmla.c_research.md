# Research: sources/llvm-project/clang/test/Sema/aarch64-fp8-intrinsics/acle_neon_fp8_fmla.c

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-fp8-intrinsics/acle_neon_fp8_fmla.c`
Purpose: verifies FP8 fused-multiply-add intrinsics require `fp8fma` and enforce valid lane indices. Important symbols are `vmlalbq_*`, `vmlaltq_*`, and `vmlall**q_*` families with both `lane` and `laneq` variants. Role: sema coverage for feature gating and immediate validation across the full FP8 FMA naming matrix.
