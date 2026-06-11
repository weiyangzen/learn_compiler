# Research: sources/llvm-project/clang/test/Sema/aarch64-sme2-intrinsics/acle_sme2_fp8_fdot.c

Source group: `group-006043-630661faf3ea`
Grouped report: `Docs/researches/groups/group-006043-630661faf3ea_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-sme2-intrinsics/acle_sme2_fp8_fdot.c`
Purpose: validates gating and lane-immediate ranges for SME FP8 dot-product intrinsics that accumulate into ZA16/ZA32.

Important symbols/configuration: `test_features` covers `svdot_lane_*`, `svdot_single_*`, and `svdot_*` with `svmfloat8_t`, `svmfloat8x2_t`, `svmfloat8x4_t`, and `fpmr`. Expected features are `sme-f8f32` or `sme-f8f16`. `test_imm` checks lane bounds `[0,3]` for ZA32 variants and `[0,7]` for ZA16 variants.

Dependencies/integration: includes `<arm_sme.h>` and enables `+sme +sme2`, but intentionally omits FP8 arithmetic subfeatures.

Risks/study notes: this file is a concise map of the FP8 dot-product API split by accumulator precision.
