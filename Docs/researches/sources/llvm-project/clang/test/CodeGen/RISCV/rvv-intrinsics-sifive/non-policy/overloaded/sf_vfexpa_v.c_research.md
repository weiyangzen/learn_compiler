# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_vfexpa_v.c

Source group: `group-005710-71b3dda7eabf`
Grouped report: `Docs/researches/groups/group-005710-71b3dda7eabf_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_vfexpa_v.c`
- Purpose: Tests overloaded non-policy `sf_vfexpa` lowering for half and float vectors.
- Important symbols/config: Unmasked and masked wrappers for `f16mf4..m8` and `f32mf2..m8`; masked calls check `llvm.riscv.sf.vfexpa.mask.*` with policy immediate `3`.
- Dependencies/integration: Requires `+xsfvfexpa` with `+zve64f` and `+zvfh`; demonstrates one intrinsic family spanning two element sizes under one extension flag.
- Risks/study notes: Good comparison point against `sf_vfexp` files: same passthrough/mask structure, different intrinsic family name.
