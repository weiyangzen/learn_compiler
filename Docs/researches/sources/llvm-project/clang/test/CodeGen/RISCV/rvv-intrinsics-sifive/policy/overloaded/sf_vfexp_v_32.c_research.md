# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/policy/overloaded/sf_vfexp_v_32.c

Source group: `group-005710-71b3dda7eabf`
Grouped report: `Docs/researches/groups/group-005710-71b3dda7eabf_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/policy/overloaded/sf_vfexp_v_32.c`
- Purpose: Overloaded policy-aware 32-bit `sf_vfexp` coverage.
- Important symbols/config: Covers `f32mf2..m8` for `_tu/_tum/_tumu/_mu`; checks same `llvm.riscv.sf.vfexp.*f32` lowering and policy immediate mapping.
- Dependencies/integration: Same role as the 16-bit overloaded file but under `+xsfvfexp32e`.
- Risks/study notes: Helpful for studying how the overloaded policy API collapses many non-overloaded builtin spellings into a smaller suffix-based surface.
