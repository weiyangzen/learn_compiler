# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_histcnt.c

Source group: `group-005148-1da297d25f3e`
Grouped report: `Docs/researches/groups/group-005148-1da297d25f3e_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_histcnt.c`
- Purpose: verifies CodeGen for SVE2 `svhistcnt` histogram-count intrinsics for 32-bit and 64-bit signed/unsigned inputs.
- Important symbols/configuration: same shared harness pattern as other SVE2 tests here: `arm_sve.h`, `SVE_ACLE_FUNC`, dual C/C++ coverage, and optional overloaded forms via `SVE_OVERLOADED_FORMS`.
- Lowering patterns: every test converts `svbool_t` to lane-width predicates and calls `llvm.aarch64.sve.histcnt.nxv4i32` or `.nxv2i64`; only `_z` forms are present in this file.
- Type behavior: return types are unsigned vectors (`svuint32_t`/`svuint64_t`) even when inputs are signed, which is important for reading the ACLE surface and expected LLVM result types.
- Integration role: this is a focused smoke test for Clang builtin-to-IR mapping of `histcnt`, not a semantic algorithm test.
- Risks/study notes: coverage is intentionally narrow compared with other files, so missing `_m`, `_x`, or scalar forms would need to be validated elsewhere; because the signed and unsigned lowerings share the same LLVM intrinsic names, type mismatches would be easy to hide without these explicit signatures.
