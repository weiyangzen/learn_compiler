# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qcadd.c

Source group: `group-005151-6dbf77f51f7f`
Grouped report: `Docs/researches/groups/group-005151-6dbf77f51f7f_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qcadd.c`
- Purpose: verifies complex saturating add ACLE builtin `svqcadd` lowers correctly for signed 8/16/32/64-bit vectors.
- Important symbols/configuration: each function hardcodes rotation immediates `90` or `270`, testing the accepted quarter-turn encodings; uses the same `SVE_ACLE_FUNC` overloaded-form shim and C/C++ `RUN:` matrix.
- Dependencies/integration: checks mapping to `llvm.aarch64.sve.sqcadd.x.*`; no predicates are involved, so IR is a direct intrinsic call returning the same vector width.
- Risks/study notes: this file validates successful constant-immediate lowering only; invalid angles and non-constant arguments are not covered, so immediate-range enforcement is outside this test’s scope.
