# Research: sources/llvm-project/clang/test/CodeGen/AArch64/fp8-intrinsics/acle_neon_fp8_cvt.c

Source group: `group-005104-7b850f459fcf`
Grouped report: `Docs/researches/groups/group-005104-7b850f459fcf_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/fp8-intrinsics/acle_neon_fp8_cvt.c`
- Purpose: ACLE Neon FP8 conversion intrinsic coverage for BF16/F16/F32 to and from FP8, including low/high-half forms and explicit FPM control.
- Important symbols/configuration: wrappers such as `vcvt1_*_mf8_fpm`, `vcvt2_*_mf8_fpm`, `vcvt*_high_*`, `vcvt_mf8_f32_fpm`, `vcvt_high_mf8_f32_fpm`, `vcvt_mf8_f16_fpm`, `vcvtq_mf8_f16_fpm`; every function first emits `llvm.aarch64.set.fpmr`.
- Dependencies: `arm_neon.h`, `+neon +bf16 +fp8`, mem2reg+sroa, C and C++ runs.
- Integration role: verifies ACLE builtin mapping onto `llvm.aarch64.neon.fp8.*` intrinsics and correct vector reshaping (`extract`, `insert`, `bitcast`) around half-width/full-width forms.
- Risks/study notes: immediate semantic differences between `cvt`, `cvtn`, `cvtl1`, `cvtl2`, low/high, and lane packing are easy to confuse; this file is the primary map from user-facing intrinsic names to backend intrinsic names.
