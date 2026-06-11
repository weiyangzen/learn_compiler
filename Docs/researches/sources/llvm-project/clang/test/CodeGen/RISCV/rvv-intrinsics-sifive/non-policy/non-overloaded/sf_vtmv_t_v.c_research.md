# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_vtmv_t_v.c

Source group: `group-005709-9e421df9500a`
Grouped report: `Docs/researches/groups/group-005709-9e421df9500a_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_vtmv_t_v.c`
- Purpose: Codegen coverage for `sf_vtmv_t_v_*` builtins that move visible vector types into a tile/state sink, spanning integer, unsigned, fp16/fp32/fp64, and bf16 `m8` forms.
- Symbols/config: Requires `+xsfmmbase` plus fp extensions; each wrapper lowers to a type-specialized `llvm.riscv.sf.vtmv.t.v.*.i64` intrinsic with `(tss, src, vl)`.
- Integration/risk/study: This file is a broad ABI smoke matrix for type-specialized tile-move helpers. Since every case is `m8`, LMUL variation is not covered in this subset.
