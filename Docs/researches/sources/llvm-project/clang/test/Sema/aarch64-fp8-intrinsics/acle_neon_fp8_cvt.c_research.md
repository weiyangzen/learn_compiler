# Research: sources/llvm-project/clang/test/Sema/aarch64-fp8-intrinsics/acle_neon_fp8_cvt.c

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-fp8-intrinsics/acle_neon_fp8_cvt.c`
Purpose: verifies FP8 conversion intrinsics stay unavailable without `+fp8`, even when other related features are on. Important symbols are `vcvt1_*`, `vcvt2_*`, and `vcvt_mf8_*_fpm` families over `mfloat8x8_t/x16_t`, `float16x{4,8}_t`, `float32x4_t`, and `fpm_t`. Role: pure feature-gating coverage for NEON ACLE FP8 conversions.
