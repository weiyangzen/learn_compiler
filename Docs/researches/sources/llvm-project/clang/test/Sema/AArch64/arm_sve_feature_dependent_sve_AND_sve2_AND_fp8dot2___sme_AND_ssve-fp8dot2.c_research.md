# Research: sources/llvm-project/clang/test/Sema/AArch64/arm_sve_feature_dependent_sve_AND_sve2_AND_fp8dot2___sme_AND_ssve-fp8dot2.c

Source group: `group-006035-d6cb587de9ed`
Grouped report: `Docs/researches/groups/group-006035-d6cb587de9ed_research.md`

## `sources/llvm-project/clang/test/Sema/AArch64/arm_sve_feature_dependent_sve_AND_sve2_AND_fp8dot2___sme_AND_ssve-fp8dot2.c`
- Purpose: tests FP8 dot-product builtins that require `sve+sve2+fp8dot2` for non-streaming code and `sme+ssve-fp8dot2` for streaming code.
- Important symbols/config: `svdot_f16_mf8_fpm`, overloaded `svdot_fpm`, `svdot_lane_*_fpm`, and `svdot_n_*_fpm`; data types include `fpm_t`, `mfloat8_t`, `svmfloat8_t`, and `svfloat16_t`. Like the bitperm file, it uses both `guard-error` and `streaming-guard-error`.
- Dependencies: `arm_sve.h`, fp8-related type support exposed by the header, AArch64 target registration, and three feature-matrix `RUN:` lines.
- Integration role: covers the split between architectural SVE2+FP8 enablement and streaming-specific SSVE FP8 enablement, ensuring the same intrinsic family maps to different legal function modes.
- Risks/study notes: lane-indexed and scalar-element forms are included, so this file is useful for spotting regressions in overloaded builtin signatures as well as feature gating.
