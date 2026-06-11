# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_vfexp_v_32.c

Source group: `group-005710-71b3dda7eabf`
Grouped report: `Docs/researches/groups/group-005710-71b3dda7eabf_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_vfexp_v_32.c`
- Purpose: Same as the 16-bit file but for 32-bit floating-point vectors.
- Important symbols/config: Covers `f32mf2` through `f32m8`, masked and unmasked; requires `+xsfvfexp32e` and `+zve32f`. Checks `llvm.riscv.sf.vfexp.*nxv{1,2,4,8,16}f32`.
- Dependencies/integration: Confirms overloaded resolution across RVV scalable vector shapes for single-precision.
- Risks/study notes: Mask-policy immediate stays `3` in non-policy masked forms; that constant is a useful contrast with policy files later.
