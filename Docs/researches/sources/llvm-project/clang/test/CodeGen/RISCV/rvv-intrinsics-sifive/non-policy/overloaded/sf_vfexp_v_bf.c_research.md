# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_vfexp_v_bf.c

Source group: `group-005710-71b3dda7eabf`
Grouped report: `Docs/researches/groups/group-005710-71b3dda7eabf_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_vfexp_v_bf.c`
- Purpose: Non-policy overloaded vector exponential tests for bfloat16 vectors.
- Important symbols/config: Uses `vbfloat16*` types from `mf4` to `m8`, masked and unmasked; feature set adds `+zvfbfmin` and `+xsfvfbfexp16e`. LLVM targets are `llvm.riscv.sf.vfexp.*bf16`.
- Dependencies/integration: Validates bf16-specific builtin exposure in `<sifive_vector.h>` and correct lowering path distinct from plain f16.
- Risks/study notes: This is a type-system test more than an arithmetic one; bf16 enablement bugs often show up as missing builtin declarations or wrong feature gating.
