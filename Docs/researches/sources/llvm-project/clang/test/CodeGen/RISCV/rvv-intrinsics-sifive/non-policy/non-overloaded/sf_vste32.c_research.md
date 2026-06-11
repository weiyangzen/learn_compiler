# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_vste32.c

Source group: `group-005709-9e421df9500a`
Grouped report: `Docs/researches/groups/group-005709-9e421df9500a_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_vste32.c`
- Purpose: `sf_vste32_*` lowering tests for `f32`, `i32`, and `u32`.
- Symbols/config: Requires `+xsfmmbase`; all variants lower to `llvm.riscv.sf.vste32.i64`.
- Integration/risk/study: This protects the ABI shape of the 32-bit store family, not runtime memory effects.
