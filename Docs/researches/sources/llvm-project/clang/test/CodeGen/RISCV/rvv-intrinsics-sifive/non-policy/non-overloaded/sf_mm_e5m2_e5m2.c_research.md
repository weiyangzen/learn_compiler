# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_mm_e5m2_e5m2.c

Source group: `group-005709-9e421df9500a`
Grouped report: `Docs/researches/groups/group-005709-9e421df9500a_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_mm_e5m2_e5m2.c`
- Purpose: Matrix-multiply lowering for both operands in `e5m2` format.
- Symbols/config: `+xsfmm32a8f`; checks `llvm.riscv.sf.mm.e5m2.e5m2.i64.nxv64i8` with width immediate `4`.
- Integration/risk/study: This closes the four-format matrix in the visible subset. The repeated structure makes drift easy if builtin spellings change.
