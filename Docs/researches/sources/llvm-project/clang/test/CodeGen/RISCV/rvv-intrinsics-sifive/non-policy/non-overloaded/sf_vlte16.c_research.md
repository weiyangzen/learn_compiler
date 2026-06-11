# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_vlte16.c

Source group: `group-005709-9e421df9500a`
Grouped report: `Docs/researches/groups/group-005709-9e421df9500a_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_vlte16.c`
- Purpose: Codegen smoke tests for `sf_vlte16_*` tile-load-like builtins across `bf16`, `f16`, `i16`, and `u16`.
- Symbols/config: Requires `+xsfmmbase` and the relevant 16-bit fp extensions; all wrappers lower to the same `llvm.riscv.sf.vlte16.i64(i64 tss, ptr base, i64 vl)` signature.
- Integration/risk/study: Because IR is type-erased to `ptr`, most type discrimination happens in the C builtin layer rather than the LLVM intrinsic. This file mainly guards ABI shape and intrinsic selection.
