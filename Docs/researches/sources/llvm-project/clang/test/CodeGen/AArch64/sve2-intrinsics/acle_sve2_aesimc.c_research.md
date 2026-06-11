# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_aesimc.c

Source group: `group-005146-4ecf596bdee1`
Grouped report: `Docs/researches/groups/group-005146-4ecf596bdee1_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_aesimc.c`
- Purpose: Tests AES inverse mix-columns intrinsic `svaesimc_u8`.
- Important symbols/config: Run lines require both `+sve2 +sve-aes` or `+sme +ssve-aes`; conditional `STREAMING` attribute mirrors other AES files. FileCheck expects single-operand `llvm.aarch64.sve.aesimc`.
- Dependencies/integration/risks/study notes: Integration role is single-operand crypto intrinsic lowering plus streaming acceptance. Because only codegen is checked, no semantic validation of AES state layout occurs here.
