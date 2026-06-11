# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_vfexp_v_16.c

Source group: `group-005710-71b3dda7eabf`
Grouped report: `Docs/researches/groups/group-005710-71b3dda7eabf_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_vfexp_v_16.c`
- Purpose: Tests overloaded non-policy vector exponential builtin for 16-bit floats, both unmasked and masked.
- Important symbols/config: Unmasked wrappers call `__riscv_sf_vfexp(vs2, vl)` for `f16mf4` through `f16m8`; masked wrappers call `__riscv_sf_vfexp(vm, vs2, vl)` and expect `llvm.riscv.sf.vfexp.mask.*` with mask-policy immediate `3`. Unmasked forms pass `poison` passthrough.
- Dependencies/integration: Requires `+xsfvfexp16e`, `+zve64x`, `+zvfh`. Demonstrates overloaded dispatch on both vector type and presence of mask argument.
- Risks/study notes: Bool mask type must track LMUL (`vbool64_t` down to `vbool2_t`); mismatches here are a common RVV frontend regression class.
