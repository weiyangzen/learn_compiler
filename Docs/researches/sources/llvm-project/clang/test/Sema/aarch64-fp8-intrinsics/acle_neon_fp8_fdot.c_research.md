# Research: sources/llvm-project/clang/test/Sema/aarch64-fp8-intrinsics/acle_neon_fp8_fdot.c

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-fp8-intrinsics/acle_neon_fp8_fdot.c`
Purpose: checks that FP8 dot-product intrinsics require `fp8dot2` or `fp8dot4`, not just `fp8`, and that lane immediates are range-checked. Important symbols are `vdot*_f16_mf8_fpm`, `vdot*_f32_mf8_fpm`, lane/laneq forms, and `test_imm`. Role: feature-plus-immediate validation for FP8 dot products; note that one expected-error string in the source appears intentionally malformed, making this file sensitive to comment maintenance.
