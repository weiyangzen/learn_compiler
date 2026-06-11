# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/policy/non-overloaded/sf_vfexp_v_32.c

Source group: `group-005710-71b3dda7eabf`
Grouped report: `Docs/researches/groups/group-005710-71b3dda7eabf_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/policy/non-overloaded/sf_vfexp_v_32.c`
- Purpose: Same policy matrix for non-overloaded 32-bit `sf_vfexp`.
- Important symbols/config: Covers `f32mf2..m8` across `_tu/_tum/_tumu/_mu`; checks `llvm.riscv.sf.vfexp.*f32` and mask policy codes `2/0/1`.
- Dependencies/integration: Requires `+xsfvfexp32e` and `+zve32f`.
- Risks/study notes: Compare with the non-policy 32-bit file: the only structural IR difference is passthrough operand source and policy immediate.
