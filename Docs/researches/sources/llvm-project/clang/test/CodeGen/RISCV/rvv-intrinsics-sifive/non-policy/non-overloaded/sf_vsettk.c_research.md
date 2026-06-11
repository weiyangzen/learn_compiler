# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_vsettk.c

Source group: `group-005709-9e421df9500a`
Grouped report: `Docs/researches/groups/group-005709-9e421df9500a_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_vsettk.c`
- Purpose: Codegen checks for `sf_vsettk` configuration builtins that return a `size_t` token/config value.
- Symbols/config: Requires `+xsfmmbase +zve64x`; explicit wrappers like `__riscv_sf_vsettk_e8w1` lower to `llvm.riscv.sf.vsettk.i64` with encoded immediates for element size (`0..3`) and width (`1..3`).
- Integration/risk/study: This is scalar control-path coverage rather than vector data movement. Study the immediate pairs to understand how the API encodes SEW/width combinations.
