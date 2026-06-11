# Research: sources/llvm-project/clang/test/CodeGen/AArch64/neon-sm4-sm3.c

Source group: `group-005109-ea40950039cd`
Grouped report: `Docs/researches/groups/group-005109-ea40950039cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/neon-sm4-sm3.c`
- Purpose: CodeGen and feature-gating test for SM3/SM4 crypto intrinsics exposed through Neon headers.
- Important symbols/configuration: positive `RUN` enables `+neon +sm4`; negative `RUN` omits `+sm4` and checks the expected always-inline feature error. Tested APIs include `vsm3partw1q_u32`, `vsm3partw2q_u32`, `vsm3ss1q_u32`, `vsm3tt1a/bq_u32`, `vsm3tt2a/bq_u32`, `vsm4eq_u32`, and `vsm4ekeyq_u32`.
- Dependencies: `arm_neon.h`; FileCheck expects `llvm.aarch64.crypto.sm3*` and `sm4*` calls; target availability allows either AArch64 or Arm registration.
- Integration role: Verifies both sides of frontend integration: the intrinsic is rejected without the required feature, and it lowers to the correct backend intrinsic when enabled.
- Risks/study notes: Positive-path tests use only legal immediates, so immediate-range enforcement is delegated to `neon-range-checks.c`. The mixed SM3/SM4 coverage in one file makes it a good overview of crypto feature-gated Neon lowering.
