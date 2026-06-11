# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_vfexpa_v_64.c

Source group: `group-005710-71b3dda7eabf`
Grouped report: `Docs/researches/groups/group-005710-71b3dda7eabf_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_vfexpa_v_64.c`
- Purpose: Extends `sf_vfexpa` coverage to f64 vectors.
- Important symbols/config: Covers `f64m1`, `m2`, `m4`, `m8`, masked and unmasked; feature gate is `+xsfvfexpa64e`. Checks scalable shapes `nxv1f64` through `nxv8f64`.
- Dependencies/integration: Validates that 64-bit support is exposed through a separate feature bit but the same overloaded API pattern.
- Risks/study notes: This file is narrow but important because f64 support often diverges in both target feature plumbing and intrinsic naming.
