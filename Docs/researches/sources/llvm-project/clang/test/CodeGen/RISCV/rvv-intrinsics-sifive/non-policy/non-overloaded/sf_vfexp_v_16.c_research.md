# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_vfexp_v_16.c

Source group: `group-005709-9e421df9500a`
Grouped report: `Docs/researches/groups/group-005709-9e421df9500a_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_vfexp_v_16.c`
- Purpose: Codegen regression for SiFive vector `vfexp` on `_Float16`, across unmasked and masked forms and visible LMULs from `mf4` through `m8`.
- Symbols/config: Requires `+xsfvfexp16e` plus `+zve64x +zvfh`; checks `llvm.riscv.sf.vfexp` / `.mask` on half-precision scalable vectors. Masked calls use policy literal `i64 3`.
- Integration/risk/study: This is a dense type/LMUL coverage matrix for one unary builtin family. The important pattern is that mask type scales with destination LMUL and the intrinsic name is shared across all half variants.
