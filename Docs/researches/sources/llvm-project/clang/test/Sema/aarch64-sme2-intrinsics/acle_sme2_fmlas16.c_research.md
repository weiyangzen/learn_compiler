# Research: sources/llvm-project/clang/test/Sema/aarch64-sme2-intrinsics/acle_sme2_fmlas16.c

Source group: `group-006043-630661faf3ea`
Grouped report: `Docs/researches/groups/group-006043-630661faf3ea_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-sme2-intrinsics/acle_sme2_fmlas16.c`
Purpose: tests feature gating and lane-immediate range checking for SME/SME2 ZA16 multiply-add/subtract operations on FP16 and BF16.

Important symbols/configuration: `test_features_f16f16` covers `svmla*`/`svmls*` single, vector, and lane forms for `f16` and `bf16`, expecting missing-feature diagnostics (`sme-f16f16` or `sme-b16b16`). `test_imm` separately verifies lane immediates are constrained to `[0,7]`.

Dependencies/integration: `<arm_sme.h>`, streaming ZA function, RUN line only has `+sme`, so all subfeature-gated calls fail. The file combines feature gating with immediate-range testing in one place.

Risks/study notes: lane-bound tests are independent of feature gating intent, so if subfeature availability changes, the immediate tests may need separation to keep coverage precise.
