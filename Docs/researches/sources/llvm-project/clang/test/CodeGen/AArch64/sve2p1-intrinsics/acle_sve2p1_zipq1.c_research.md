# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_zipq1.c

Source group: `group-005161-a656727fd17f`
Grouped report: `Docs/researches/groups/group-005161-a656727fd17f_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_zipq1.c`
- Purpose: CodeGen coverage for `svzipq1_*`, ensuring each typed ACLE call lowers to `llvm.aarch64.sve.zipq1.*`.
- Important symbols/config: Same `SVE_ACLE_FUNC` and `ATTR` pattern as `uzpq2`; typed entry points span integer, floating, `bfloat16`, and `mfloat8`.
- Dependencies: `<arm_sve.h>`, SVE2.1/SME2.1 feature combinations, `opt` cleanup passes, and FileCheck C/C++ prefixes.
- Integration role: Validates that the frontend selects the `zipq1` builtin family and preserves scalable vector element typing in IR (`nxv16i8`, `nxv8i16`, `nxv4f32`, `nxv8bf16`, etc.).
- Risks: Only positive lowering paths are checked; signed vs unsigned integer cases intentionally share identical IR shapes, so this file cannot catch semantic bugs above the builtin-selection layer.
- Study notes: The repeated pattern makes this a type-matrix test more than an algorithmic test; useful for auditing newly added element kinds like `svmfloat8_t`.
