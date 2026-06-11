# Research: sources/llvm-project/clang/test/Sema/AArch64/arm_sve_feature_dependent_sve_AND_sve2_AND_fp8dot4___sme_AND_ssve-fp8dot4.c

Source group: `group-006035-d6cb587de9ed`
Grouped report: `Docs/researches/groups/group-006035-d6cb587de9ed_research.md`

## `sources/llvm-project/clang/test/Sema/AArch64/arm_sve_feature_dependent_sve_AND_sve2_AND_fp8dot4___sme_AND_ssve-fp8dot4.c`
- Purpose: same mode/feature-gating pattern as fp8dot2, but for FP8 dot4 accumulation into `svfloat32_t`.
- Important symbols/config: `svdot_f32_mf8_fpm`, overloaded `svdot_fpm`, lane and scalar `_n_` forms, with `fpm_t`, `mfloat8_t`, `svmfloat8_t`, and `svfloat32_t`. Guards are `sve,sve2,fp8dot4` vs. `sme,ssve-fp8dot4`.
- Dependencies: `arm_sve.h`, AArch64 target support, `%clang_cc1 -verify`, and the fp8dot4 target feature flag in the `RUN:` lines.
- Integration role: separates dot4 coverage from dot2 so Clang’s feature-to-builtin mapping can regress independently for the two FP8 extensions.
- Risks/study notes: structure is nearly identical to the fp8dot2 test, so generator consistency matters; any manual divergence between the two would be suspicious.
