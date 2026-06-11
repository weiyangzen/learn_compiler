# Research: sources/llvm-project/clang/test/Sema/aarch64-sve2-intrinsics/acle_sve2_fp8.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-sve2-intrinsics/acle_sve2_fp8.c`
Negative test for FP8 SVE intrinsics under `+sve +bf16` without the required FP8 subfeatures. `test_features` covers conversion, dot-product, and FMA-style intrinsics over `svmfloat8_t`, `mfloat8_t`, and `fpm_t`; `test_imm_range` separately checks lane immediates for valid bounds. It depends on `<arm_sve.h>` and verifies both feature gating (`fp8`, `fp8dot2`, `fp8dot4`, `fp8fma`) and constant-range checking; study note: this file is a compact map of the feature split between base FP8 conversion and FP8 dot/FMA subsets.
