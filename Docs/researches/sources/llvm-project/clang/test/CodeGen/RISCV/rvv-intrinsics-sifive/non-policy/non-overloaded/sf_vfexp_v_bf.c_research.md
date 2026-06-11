# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_vfexp_v_bf.c

Source group: `group-005709-9e421df9500a`
Grouped report: `Docs/researches/groups/group-005709-9e421df9500a_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_vfexp_v_bf.c`
- Purpose: `vfexp` lowering coverage for `bfloat16` vector types.
- Symbols/config: Requires `+xsfvfbfexp16e` and `+zvfbfmin`; checks `llvm.riscv.sf.vfexp{.mask}` on `bf16` scalable vectors from `mf4` to `m8`.
- Integration/risk/study: This file shows that bf16 uses the same LLVM intrinsic family name with a different element type spelling. It is especially useful for checking header/frontend support for `vbfloat16*` types.
