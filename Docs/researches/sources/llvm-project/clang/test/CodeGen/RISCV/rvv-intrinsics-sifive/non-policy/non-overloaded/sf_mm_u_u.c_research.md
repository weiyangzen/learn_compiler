# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_mm_u_u.c

Source group: `group-005709-9e421df9500a`
Grouped report: `Docs/researches/groups/group-005709-9e421df9500a_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_mm_u_u.c`
- Purpose: Unsigned-by-unsigned integer matrix-multiply lowering test.
- Symbols/config: `+xsfmm32a8i`; checks `llvm.riscv.sf.mm.u.u.i64.nxv64i8.nxv64i8`.
- Integration/risk/study: This completes the visible signedness matrix for integer `sf_mm`. As elsewhere, only call formation is verified.
