# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_vste16.c

Source group: `group-005710-71b3dda7eabf`
Grouped report: `Docs/researches/groups/group-005710-71b3dda7eabf_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_vste16.c`
- Purpose: Tests overloaded 16-bit store-entry builtin lowering.
- Important symbols/config: `__riscv_sf_vste16(tss, base, vl)` is exercised with bf16/f16/i16/u16 pointers and always lowers to `llvm.riscv.sf.vste16.i64`.
- Dependencies/integration: Mirrors `sf_vlte16.c`, but for store-side tile/vector movement.
- Risks/study notes: Load/store symmetry means this is mostly guarding separate builtin declaration sets in the header.
