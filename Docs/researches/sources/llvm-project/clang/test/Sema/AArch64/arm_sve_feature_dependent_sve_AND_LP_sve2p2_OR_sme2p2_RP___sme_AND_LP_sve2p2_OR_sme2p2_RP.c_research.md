# Research: sources/llvm-project/clang/test/Sema/AArch64/arm_sve_feature_dependent_sve_AND_LP_sve2p2_OR_sme2p2_RP___sme_AND_LP_sve2p2_OR_sme2p2_RP.c

Source group: `group-006034-acb512fc7d16`
Grouped report: `Docs/researches/groups/group-006034-acb512fc7d16_research.md`

## `sources/llvm-project/clang/test/Sema/AArch64/arm_sve_feature_dependent_sve_AND_LP_sve2p2_OR_sme2p2_RP___sme_AND_LP_sve2p2_OR_sme2p2_RP.c`
Purpose: positive compile-only test for builtins enabled by `sve + (sve2p2|sme2p2)` and likewise in streaming mode under `sme + (sve2p2|sme2p2)`. Two `RUN` lines validate both feature combinations.

Important symbols/configuration: the three functions exercise conversion/narrowing builtins (`svcvtlt_*`, `svcvtnt_*`, `svcvtxnt_*`), predicate tests (`svfirstp_b*`, `svlastp_b*`), and rounding-to-integer variants (`svrint32x/z*`, `svrint64x/z*`) in merge/x/zeroing forms over `svfloat32_t` and `svfloat64_t`. The file is smaller and tightly focused on new FP/predicate APIs.

Dependencies/integration role: depends on `<arm_sve.h>` plus Clang’s verification harness. It integrates as a feature boundary check for the SVE2.2/SME2.2 additions rather than a broad overload matrix.

Risks/study notes: the dense naming around `cvtlt/cvtnt/cvtxnt` and `rint32x/rint32z/rint64x/rint64z` makes this a likely place for generator or header suffix mistakes. Useful study angle: these APIs are tested as valid in both standard and streaming contexts when the appropriate paired feature is present.
