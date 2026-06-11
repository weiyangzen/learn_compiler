# Research: sources/llvm-project/clang/test/Sema/AArch64/arm_sve_feature_dependent_sve_AND_LP_sve2p3_OR_sme2p3_RP___sme_AND_LP_sve2p3_OR_sme2p3_RP.c

Source group: `group-006034-acb512fc7d16`
Grouped report: `Docs/researches/groups/group-006034-acb512fc7d16_research.md`

## `sources/llvm-project/clang/test/Sema/AArch64/arm_sve_feature_dependent_sve_AND_LP_sve2p3_OR_sme2p3_RP___sme_AND_LP_sve2p3_OR_sme2p3_RP.c`
Purpose: positive Sema coverage for `sve + (sve2p3|sme2p3)` and matching streaming availability under `sme + (sve2p3|sme2p3)`. Both feature combinations are compiled with no expected diagnostics.

Important symbols/configuration: coverage centers on new arithmetic and narrowing forms: widening absolute differences (`svabal*` with vector and scalar `_n_` variants), pairwise add/add-subtract (`svaddqp*`, `svaddsubp*`), 8-bit dot-product into 16-bit accumulators (`svdot*` over signed/unsigned lanes and scalar immediates), saturating narrowing shifts (`svqrshrn*`, `svqrshrun*`, `svqshrn*`, `svqshrun*`), and predicate-controlled pairwise subtract (`svsubp_{m,x,z}` plus typed suffixes).

Dependencies/integration role: `<arm_sve.h>` is again the only source dependency, while the lit harness checks frontend builtin exposure. This file broadens the regression surface for SVE2.3/SME2.3 arithmetic APIs across overloaded and explicitly typed spellings.

Risks/study notes: many APIs here combine scalar, vector, lane, and saturating-narrow variants, so overload mismatches are the main hazard. Study-wise, this file shows how later SVE revisions add richer integer arithmetic rather than just FP/predicate features.
