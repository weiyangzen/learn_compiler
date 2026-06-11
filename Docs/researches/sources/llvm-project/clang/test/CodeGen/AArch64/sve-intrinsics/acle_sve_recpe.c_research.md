# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_recpe.c

Source group: `group-005139-2bd86e1c3b78`
Grouped report: `Docs/researches/groups/group-005139-2bd86e1c3b78_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_recpe.c`
- Purpose: Covers unpredicated reciprocal-estimate builtins `svrecpe_f16/f32/f64`.
- Important symbols/configuration: Shared `MODE_ATTR` and `SVE_ACLE_FUNC`; `RUN` lines test C/C++, overloaded and non-overloaded forms, under `+sve` and assembly-only `+sme`.
- Dependencies/integration role: Verifies direct lowering to `llvm.aarch64.sve.frecpe.x.nxv8f16/nxv4f32/nxv2f64` with no predicate conversion or inactive-lane handling.
- Risks/study notes: This is a straightforward type-mapping test. Its value is mainly in guarding ACLE spelling resolution and intrinsic selection across the three floating-point lane widths.
