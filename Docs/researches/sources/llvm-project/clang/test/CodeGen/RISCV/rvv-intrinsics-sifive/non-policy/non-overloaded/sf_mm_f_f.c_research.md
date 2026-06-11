# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_mm_f_f.c

Source group: `group-005709-9e421df9500a`
Grouped report: `Docs/researches/groups/group-005709-9e421df9500a_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_mm_f_f.c`
- Purpose: SiFive matrix-multiply codegen coverage for floating-point operands at three visible precisions: `f16`, `f32`, and `f64`.
- Symbols/config: Requires `+xsfmm32a16f +xsfmm32a32f +xsfmm64a64f` plus `+zvfhmin +zve64d`; checks `llvm.riscv.sf.mm.f.f.i64` with vector types `nxv32f16`, `nxv16f32`, and `nxv8f64`, and width immediates `2` or `1`.
- Integration/risk/study: This file demonstrates that the same logical operation family is exposed through different extension gates and vector element types. It is pure lowering coverage, not numerical validation.
