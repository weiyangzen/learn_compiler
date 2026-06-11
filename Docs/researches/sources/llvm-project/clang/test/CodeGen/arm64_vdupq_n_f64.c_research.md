# Research: sources/llvm-project/clang/test/CodeGen/arm64_vdupq_n_f64.c

Source group: `group-005750-b4535251e69e`
Grouped report: `Docs/researches/groups/group-005750-b4535251e69e_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm64_vdupq_n_f64.c`
Purpose: optimized IR test for scalar/vector duplication and alias intrinsics. Important symbols are `test_vdupq_n_f64`, `test_vdupq_n_f32`, `test_vdupq_lane_f64`, `test_vmovq_n_f64`, `test_vmov_n_f16`, and `test_vmovq_n_f16`; checks are after `mem2reg,sroa` and expect explicit `insertelement` chains or a `shufflevector` duplication of a `<1 x double>` lane. Dependency is `arm_neon.h`. Integration role: gives a stronger, normalized IR contract than `arm64_vdup.c`. Risk/study note: because the file checks post-optimization IR, unrelated optimization changes may force updates.
