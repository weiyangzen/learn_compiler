# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/policy/overloaded/sf_vfexpa_v.c

Source group: `group-005710-71b3dda7eabf`
Grouped report: `Docs/researches/groups/group-005710-71b3dda7eabf_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/policy/overloaded/sf_vfexpa_v.c`
- Purpose: Overloaded policy-aware `sf_vfexpa` coverage for half and float vectors.
- Important symbols/config: Uses overloaded helpers `__riscv_sf_vfexpa_tu/_tum/_tumu/_mu`; covers `f16mf4..m8` and `f32mf2..m8`. Checks `llvm.riscv.sf.vfexpa.*` and masked policy encodings `2/0/1`.
- Dependencies/integration: Tests the public overloaded API for `vfexpa` against the same intrinsic contract used in non-overloaded policy files.
- Risks/study notes: This is the largest API-surface regression net in the set: multiple element sizes, mask types, and policy suffixes all converge here.
