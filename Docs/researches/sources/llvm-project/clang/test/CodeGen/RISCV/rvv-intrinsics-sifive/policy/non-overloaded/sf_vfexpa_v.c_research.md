# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/policy/non-overloaded/sf_vfexpa_v.c

Source group: `group-005710-71b3dda7eabf`
Grouped report: `Docs/researches/groups/group-005710-71b3dda7eabf_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/policy/non-overloaded/sf_vfexpa_v.c`
- Purpose: Policy-aware, non-overloaded `sf_vfexpa` coverage for half and float vectors.
- Important symbols/config: Covers `f16mf4..m8` and `f32mf2..m8` across `_tu/_tum/_tumu/_mu`; masked forms lower to `llvm.riscv.sf.vfexpa.mask.*` with policy codes `2/0/1`.
- Dependencies/integration: Needs `+xsfvfexpa`, `+zve64f`, `+zvfh`.
- Risks/study notes: This is the `vfexpa` analogue of the `vfexp` policy files; useful for comparing whether both intrinsic families use the same policy encoding contract.
