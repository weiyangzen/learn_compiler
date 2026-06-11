# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/policy/non-overloaded/sf_vfexpa_v_64.c

Source group: `group-005710-71b3dda7eabf`
Grouped report: `Docs/researches/groups/group-005710-71b3dda7eabf_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/policy/non-overloaded/sf_vfexpa_v_64.c`
- Purpose: Policy-aware non-overloaded `sf_vfexpa` coverage for f64 vectors.
- Important symbols/config: Covers `f64m1..m8` across `_tu/_tum/_tumu/_mu`; feature gate is `+xsfvfexpa64e`.
- Dependencies/integration: Confirms that the separate 64-bit extension still follows the common policy-immediate convention.
- Risks/study notes: Small, but important as a consistency check between 32/16-bit and 64-bit extensions.
