# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_mm_e4m3_e5m2.c

Source group: `group-005710-71b3dda7eabf`
Grouped report: `Docs/researches/groups/group-005710-71b3dda7eabf_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_mm_e4m3_e5m2.c`
- Purpose: Same matrix-multiply lowering check, but mixed FP8 formats `e4m3 x e5m2`.
- Important symbols/config: Wrapper calls `__riscv_sf_mm_e4m3_e5m2`; LLVM symbol must be `llvm.riscv.sf.mm.e4m3.e5m2.i64.nxv64i8` with width immediate `4`.
- Dependencies/integration: Depends on `+xsfmm32a8f` and overloaded declaration resolution from the header.
- Risks/study notes: Useful for catching wrong intrinsic name selection when only the exponent/mantissa format pair changes.
