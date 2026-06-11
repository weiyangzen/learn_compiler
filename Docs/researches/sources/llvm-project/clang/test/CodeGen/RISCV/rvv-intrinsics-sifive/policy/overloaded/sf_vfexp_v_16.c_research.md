# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/policy/overloaded/sf_vfexp_v_16.c

Source group: `group-005710-71b3dda7eabf`
Grouped report: `Docs/researches/groups/group-005710-71b3dda7eabf_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/policy/overloaded/sf_vfexp_v_16.c`
- Purpose: Tests overloaded policy-aware 16-bit `sf_vfexp` API forms.
- Important symbols/config: Uses overloaded names `__riscv_sf_vfexp_tu`, `_tum`, `_tumu`, `_mu` instead of type-spelled builtin names; covers `f16mf2..m8` for `_tu` and `f16mf4..m8` for masked variants. LLVM checks match the same policy codes as non-overloaded tests.
- Dependencies/integration: Relies on `<sifive_vector.h>` overload resolution and explicit policy suffix helpers.
- Risks/study notes: This file mainly tests the public convenience API surface; it should stay behaviorally aligned with the non-overloaded policy file above.
