# Research: sources/llvm-project/clang/test/Sema/AArch64/arm_sve_feature_dependent_sve_AND_bf16___sme_AND_bf16.c

Source group: `group-006034-acb512fc7d16`
Grouped report: `Docs/researches/groups/group-006034-acb512fc7d16_research.md`

## `sources/llvm-project/clang/test/Sema/AArch64/arm_sve_feature_dependent_sve_AND_bf16___sme_AND_bf16.c`
Purpose: positive compile-only test for BF16-dependent SVE builtins with `guard="sve,bf16"` and streaming guard `sme,bf16`. The run enables `+bf16 +sme +sve`, and all contexts must compile cleanly.

Important symbols/configuration: the three test functions exercise BF16 dot-product and BF16 matrix-like accumulate instructions (`svbfdot*`, `svbfmlalb*`, `svbfmlalt*`) plus BF16 conversion APIs (`svcvt_bf16_*`, `svcvtnt_bf16_*`). Both overloaded names and typed suffixes are covered, including scalar `_n_` and lane variants.

Dependencies/integration role: depends on `<arm_sve.h>` exposing BF16 scalar/vector types and intrinsics. In the suite this is the targeted regression test for BF16 feature gating independent of the later `sve2p*` families.

Risks/study notes: the main subtlety is distinguishing generic `svcvt_*` overloads from explicit `_bf16_` suffixed forms. Because the file is positive in all three contexts, it helps confirm that BF16 is a feature gate, not a streaming-mode restriction.
