# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_vste16.c

Source group: `group-005709-9e421df9500a`
Grouped report: `Docs/researches/groups/group-005709-9e421df9500a_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_vste16.c`
- Purpose: Codegen smoke tests for `sf_vste16_*` tile-store-like builtins across `bf16`, `f16`, `i16`, and `u16`.
- Symbols/config: Requires `+xsfmmbase` plus the needed 16-bit fp extensions; all wrappers lower to `llvm.riscv.sf.vste16.i64(i64 tss, ptr base, i64 vl)`.
- Integration/risk/study: This is the store-side counterpart to `sf_vlte16.c`. Again, the visible IR is pointer-typed and type-erased, so frontend builtin definitions carry most of the type safety.
