# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_aesd.c

Source group: `group-005146-4ecf596bdee1`
Grouped report: `Docs/researches/groups/group-005146-4ecf596bdee1_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_aesd.c`
- Purpose: Verifies AES decrypt round intrinsic `svaesd_u8` for SVE and SME-streaming-enabled builds.
- Important symbols/config: Run lines cover `+sve +sve-aes` and `+sme +ssve-aes`; `STREAMING` expands to `__arm_streaming` only under `__ARM_FEATURE_SME`. FileCheck expects `llvm.aarch64.sve.aesd`.
- Dependencies/integration/risks/study notes: Integration role is feature gating plus attribute compatibility, not overload breadth. Only `svuint8_t` is tested because AES operates on byte vectors.
