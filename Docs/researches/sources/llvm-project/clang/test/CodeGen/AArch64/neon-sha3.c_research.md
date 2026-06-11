# Research: sources/llvm-project/clang/test/CodeGen/AArch64/neon-sha3.c

Source group: `group-005109-ea40950039cd`
Grouped report: `Docs/researches/groups/group-005109-ea40950039cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/neon-sha3.c`
- Purpose: CodeGen checks for SHA3-related AArch64 crypto intrinsics and associated SHA-512 helpers exposed through `arm_neon.h`.
- Important symbols/configuration: `RUN` enables `+neon +sha3`; tests `vsha512hq_u64`, `vsha512h2q_u64`, `vsha512su0q_u64`, `vsha512su1q_u64`, `vrax1q_u64`, `vxarq_u64`, `vbcaxq_*`, and `veor3q_*`; FileCheck looks for `llvm.aarch64.crypto.*` calls.
- Dependencies: `arm_neon.h`; target registration allows either AArch64 or Arm, but the triple is AArch64 Linux GNU.
- Integration role: Ensures the frontend selects the correct crypto intrinsic name for each element width and signed/unsigned overload family.
- Risks/study notes: The result values are intentionally unused because only lowering matters. This file checks presence of feature-enabled lowering, not feature-gating failures or semantic correctness of the crypto operations.
