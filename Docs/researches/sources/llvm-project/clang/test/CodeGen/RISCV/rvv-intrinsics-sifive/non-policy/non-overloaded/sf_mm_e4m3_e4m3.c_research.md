# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_mm_e4m3_e4m3.c

Source group: `group-005709-9e421df9500a`
Grouped report: `Docs/researches/groups/group-005709-9e421df9500a_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_mm_e4m3_e4m3.c`
- Purpose: Codegen check for a SiFive matrix-multiply builtin using `e4m3` inputs on both operands.
- Symbols/config: Requires `+xsfmm32a8f`; explicit builtin `__riscv_sf_mm_e4m3_e4m3_w4_u8m8_u8m8` lowers to `llvm.riscv.sf.mm.e4m3.e4m3.i64.nxv64i8` with control immediate `0` and width immediate `4`.
- Integration/risk/study: This is ABI/lowering coverage for a non-overloaded custom intrinsic wrapper. The test only checks call shape and encoded width, not numeric matrix semantics.
