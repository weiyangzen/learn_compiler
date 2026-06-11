# Research: sources/llvm-project/clang/test/Sema/aarch64-sme2-intrinsics/acle_sme2_add_sub_za16.c

Source group: `group-006043-630661faf3ea`
Grouped report: `Docs/researches/groups/group-006043-630661faf3ea_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-sme2-intrinsics/acle_sme2_add_sub_za16.c`
Purpose: verifies SME2 ZA16 add/sub intrinsics reject calls when required subfeatures are missing.

Important symbols/configuration: `test_features` calls `svadd_za16_*` and `svsub_za16_*` on `f16` and `bf16` vector-group forms. Expected diagnostics distinguish `sme-f16f16|sme-f8f16` for FP16 operations from `sme-b16b16` for BF16 operations.

Dependencies/integration: includes `<arm_sme.h>` but RUN line enables only `+sme`, not `+sme2` or the required arithmetic subfeatures. It is a feature-gating test for newer SME2-style APIs.

Risks/study notes: the exact required-feature strings matter; this file checks not just failure, but correct dependency decomposition.
