# Research: sources/llvm-project/clang/test/CodeGen/AArch64/targetattr-crypto.c

Source group: `group-005162-bafc4708abf9`
Grouped report: `Docs/researches/groups/group-005162-bafc4708abf9_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/targetattr-crypto.c`
Purpose: checks multiple spellings of crypto-enabling target attributes and confirms they authorize AES/SHA2 NEON intrinsics. It also preserves negative tests for missing crypto features.

Important symbols/configuration: functions use `target("+crypto")`, `target("crypto")`, `target("arch=armv8.2-a+crypto")`, CPU-specific forms like `cpu=cortex-a55+crypto`, and split feature form `+sha2+aes`. `test_errors` intentionally calls `vaeseq_u8` and `vsha1su1q_u32` without crypto and expects diagnostics.

Dependencies/integration: depends on `<arm_neon.h>` and Clang’s parsing/normalization of target strings. The `FIXME` around `cortex-a55+crypto` records an intentional inconsistency with `-mcpu` handling.

Risks/study notes: this file is a good map of accepted target-string syntax variants. Because there are no FileCheck assertions, it is mainly a semantic acceptance/regression test.
