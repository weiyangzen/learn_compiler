# Research: sources/llvm-project/clang/test/Sema/aarch64-fp8-intrinsics/acle_sme2_fp8_cvt.c

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-fp8-intrinsics/acle_sme2_fp8_cvt.c`
Purpose: streaming-function test that SME2 FP8 conversion builtins reject when only `+sme` is enabled. Important symbols are `svcvtl*`, `svcvt*`, `svcvt_mf8_*`, and `svcvtn_mf8_f32_x4_fpm` over SVE tuple types. Role: checks combined feature requirements `sme,sme2,fp8`, not just streaming state.
