# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_mm_e4m3_e5m2.c

Source group: `group-005709-9e421df9500a`
Grouped report: `Docs/researches/groups/group-005709-9e421df9500a_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_mm_e4m3_e5m2.c`
- Purpose: Same matrix-multiply lowering pattern, but with `e4m3`/`e5m2` operand format pairing.
- Symbols/config: Uses `+xsfmm32a8f`; checks `llvm.riscv.sf.mm.e4m3.e5m2.i64.nxv64i8` and width immediate `4`.
- Integration/risk/study: The main study point is intrinsic-name mangling for mixed operand encodings. Like the other `sf_mm_*` files, it is a thin wrapper regression.
