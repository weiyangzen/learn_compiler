# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_mm_s_s.c

Source group: `group-005709-9e421df9500a`
Grouped report: `Docs/researches/groups/group-005709-9e421df9500a_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_mm_s_s.c`
- Purpose: Signed-by-signed integer matrix-multiply lowering test.
- Symbols/config: Requires `+xsfmm32a8i`; explicit builtin lowers to `llvm.riscv.sf.mm.s.s.i64.nxv64i8.nxv64i8` with width immediate `4`.
- Integration/risk/study: Useful as the signed baseline for the integer `sf_mm` family. The vector type alone does not encode signedness in IR, so builtin naming is the main frontend contract being checked.
