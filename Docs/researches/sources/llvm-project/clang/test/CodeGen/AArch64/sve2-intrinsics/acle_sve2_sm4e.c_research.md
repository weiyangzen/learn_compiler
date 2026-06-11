# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_sm4e.c

Source group: `group-005155-4f7ab8872fa1`
Grouped report: `Docs/researches/groups/group-005155-4f7ab8872fa1_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_sm4e.c`
- Purpose: Minimal CodeGen check for the SVE SM4 round intrinsic `svsm4e_u32`.
- Important symbols/config: Uses `+sve +sve-sm4` instead of `+sve2`; `-fclang-abi-compat=latest`; only one function is needed because the intrinsic is fixed to `svuint32_t`.
- Dependencies: `arm_sve.h`, SM4 target feature, LLVM intrinsic `llvm.aarch64.sve.sm4e`.
- Integration role: Confirms ACLE exposure for the SM4 crypto extension is wired independently of generic SVE2 arithmetic coverage.
- Risks: Single-path smoke test only; no overloaded-type diversity or predicate behavior.
- Study notes: Distinguish this file from generic SVE2 tests by feature gating on `+sve-sm4`.
