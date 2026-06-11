# Research: sources/llvm-project/clang/test/Sema/AArch64/arm_sve_feature_dependent_sve_AND_LP_sve2_OR_sme2_RP_AND_fp8___sme_AND_sme2_AND_fp8.c

Source group: `group-006032-7078883b560c`
Grouped report: `Docs/researches/groups/group-006032-7078883b560c_research.md`

## `sources/llvm-project/clang/test/Sema/AArch64/arm_sve_feature_dependent_sve_AND_LP_sve2_OR_sme2_RP_AND_fp8___sme_AND_sme2_AND_fp8.c`
This SVE test covers FP8 conversion builtins from `arm_sve.h` under `guard="sve,(sve2|sme2),fp8"` and a non-streaming restriction. Key symbols are FP8 conversion families such as `svcvt1_*_fpm`, `svcvt2_*_fpm`, `svcvtlt*_*_fpm`, `svcvtn*_mf8_*_fpm`, and `svcvtnt_mf8_*_fpm`, using `svmfloat8_t`, `svbfloat16x2_t`, `svfloat16x2_t`, `svfloat32x2_t`, and `fpm_t`. `test()` is expected to pass under the two valid feature configurations from the `RUN` lines, while both streaming functions must emit `guard-error` diagnostics. Its integration role is to prove Clang distinguishes feature availability from execution-mode legality for FP8 SVE builtins. Risk is similar to the faminmax file: strong guard coverage, but no verification of conversion semantics, rounding mode behavior, or IR lowering.
