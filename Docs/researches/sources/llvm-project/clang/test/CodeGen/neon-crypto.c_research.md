# Research: sources/llvm-project/clang/test/CodeGen/neon-crypto.c

Source group: `group-005772-78372921834f`
Grouped report: `Docs/researches/groups/group-005772-78372921834f_research.md`

## `sources/llvm-project/clang/test/CodeGen/neon-crypto.c`
Purpose: CodeGen regression test for ARM/AArch64 NEON crypto intrinsics, verifying that `<arm_neon.h>` wrappers lower to the expected LLVM crypto intrinsics and that missing target features diagnose correctly.  
Important symbols/configuration: `vaeseq_u8`, `vaesdq_u8`, `vaesmcq_u8`, `vaesimcq_u8`, SHA1/SHA256 helpers, plus `RUN` lines that vary triples and `+neon/+sha2/+aes`; `CHECK-NO-CRYPTO` ensures `always_inline` feature gating fires on AArch64 without `+aes`.  
Dependencies/integration: depends on Clang builtin headers, target feature plumbing, and LLVM intrinsic naming differences (`llvm.arm.neon.*` vs `llvm.aarch64.crypto.*`).  
Risks/study notes: broad intrinsic coverage means failures usually point to builtin lowering or feature-availability regressions, not algorithmic bugs; useful as a map from public ACLE names to IR intrinsic names.
