# Research: sources/llvm-project/clang/test/Sema/AArch64/arm_sve_feature_dependent_sve_AND_sve-aes___sme_AND_ssve-aes.c

Source group: `group-006034-acb512fc7d16`
Grouped report: `Docs/researches/groups/group-006034-acb512fc7d16_research.md`

## `sources/llvm-project/clang/test/Sema/AArch64/arm_sve_feature_dependent_sve_AND_sve-aes___sme_AND_ssve-aes.c`
Purpose: strongest mixed-context test in this group: these AES builtins require `sve-aes` for declaration but are only legal from streaming functions with `ssve-aes`. Non-streaming code and plain streaming code each fail for different reasons.

Important symbols/configuration: `test` marks every call with `streaming-guard-error` expecting “builtin can only be called from a streaming function”. `test_streaming` marks the same calls with `guard-error` expecting “builtin can only be called from a non-streaming function”. `test_streaming_compatible` expects both diagnostics on each call. Covered APIs are `svaesd*`, `svaese*`, `svaesimc*`, `svaesmc*`, and carryless multiply pairs `svpmullb_pair*`, `svpmullt_pair*`.

Dependencies/integration role: depends on `<arm_sve.h>`, lit verify categories `guard` and `streaming-guard`, and three different `RUN` configurations to separate diagnostic classes. This file is effectively a semantic matrix test for contradictory context requirements resolved by `ssve-aes`.

Risks/study notes: this is the clearest stress case for Clang’s context-sensitive builtin diagnostics. If diagnostic categories, wording, or ordering change, this file is likely to fail first; it is a useful anchor for studying how streaming-only and non-streaming-only checks interact on the same builtin family.
