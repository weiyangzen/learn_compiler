# Research: sources/llvm-project/clang/test/Sema/AArch64/arm_sve_feature_dependent_sve_AND_LP_sve2_OR_sme2_RP_AND_faminmax___sme_AND_sme2_AND_faminmax.c

Source group: `group-006032-7078883b560c`
Grouped report: `Docs/researches/groups/group-006032-7078883b560c_research.md`

## `sources/llvm-project/clang/test/Sema/AArch64/arm_sve_feature_dependent_sve_AND_LP_sve2_OR_sme2_RP_AND_faminmax___sme_AND_sme2_AND_faminmax.c`
This file is different in intent: it tests SVE feature-dependent builtins from `arm_sve.h`, not SME ZA intrinsics. The `RUN` lines encode two acceptance configurations, `sve + sve2 + faminmax` and `sve + sme2 + faminmax`, then use `test_streaming()` and `test_streaming_compatible()` to assert these builtins are still forbidden in streaming contexts with `guard-error {{builtin can only be called from a non-streaming function}}`. Important symbols are the `svamax*` and `svamin*` families, including typed, overloaded, and `_n_` scalar forms over `f16/f32/f64`. Integration role is to verify both feature-expression resolution (`sve,(sve2|sme2),faminmax`) and the separate non-streaming requirement. Main study note: visible comments show SME2 can satisfy the feature dependency, but not the streaming-context rule.
