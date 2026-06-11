# Research: sources/llvm-project/clang/test/Sema/AArch64/arm_sve_feature_dependent_sve_AND_sve-aes2___sme_AND_sve-aes2_AND_ssve-aes.c

Source group: `group-006034-acb512fc7d16`
Grouped report: `Docs/researches/groups/group-006034-acb512fc7d16_research.md`

## `sources/llvm-project/clang/test/Sema/AArch64/arm_sve_feature_dependent_sve_AND_sve-aes2___sme_AND_sve-aes2_AND_ssve-aes.c`
Purpose: mixed guard test for builtins requiring `sve-aes2` in non-streaming code but additionally `ssve-aes` in streaming contexts. The normal `test` function is expected to compile; streaming functions are expected to fail.

Important symbols/configuration: covered APIs are AES lane operations (`svaesd_lane*`, `svaesdimc_lane*`, `svaese_lane*`, `svaesemc_lane*`) and polynomial multiply helpers (`svpmlal_pair*`, `svpmull_pair*`). `test_streaming` and `test_streaming_compatible` annotate every call with `guard-error` for “builtin can only be called from a non-streaming function”, while the second `RUN` adds `+ssve-aes` and expects success.

Dependencies/integration role: depends on `<arm_sve.h>` and multiple `-verify` modes. The integration role is to enforce that these AES2/polynomial pair intrinsics are barred from streaming mode unless the streaming AES extension is present.

Risks/study notes: this file is a good reference for dual-mode gating where a builtin is valid in plain SVE but not in streaming code under the same base feature set. The `_x2/_x4` lane overloads also make it sensitive to tuple-type declaration regressions.
