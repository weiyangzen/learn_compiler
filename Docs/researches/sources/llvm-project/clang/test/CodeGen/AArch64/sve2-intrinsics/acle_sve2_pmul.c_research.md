# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_pmul.c

Source group: `group-005150-7e2c2641f240`
Grouped report: `Docs/researches/groups/group-005150-7e2c2641f240_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_pmul.c`
- Purpose: Minimal coverage for polynomial multiply `svpmul_u8` and scalar-broadcast `svpmul_n_u8`.
- Important symbols/configuration: Standard SVE2 test harness; only unsigned 8-bit forms exist in the visible file.
- Dependencies/integration: Both forms lower to `llvm.aarch64.sve.pmul.nxv16i8`; the `_n_` variant explicitly splats the scalar operand first.
- Risks/study notes: This is a small but important reference that polynomial multiply uses its own intrinsic family, separate from integer `mul`.
