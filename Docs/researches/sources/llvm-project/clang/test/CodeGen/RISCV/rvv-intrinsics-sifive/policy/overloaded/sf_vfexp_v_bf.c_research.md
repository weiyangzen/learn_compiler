# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/policy/overloaded/sf_vfexp_v_bf.c

Source group: `group-005710-71b3dda7eabf`
Grouped report: `Docs/researches/groups/group-005710-71b3dda7eabf_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/policy/overloaded/sf_vfexp_v_bf.c`
- Purpose: Overloaded policy-aware bf16 `sf_vfexp` coverage.
- Important symbols/config: Covers `vbfloat16mf4..m8` across `_tu/_tum/_tumu/_mu`; LLVM lowering is the bf16 variant with policy codes `2/0/1`.
- Dependencies/integration: Depends on bf16 enablement plus overloaded policy helper declarations in the header.
- Risks/study notes: Good place to compare with both overloaded f16/f32 files and the non-overloaded bf16 file to understand API-layer differences versus IR sameness.
