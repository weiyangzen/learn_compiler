# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_mm_e5m2_e4m3.c

Source group: `group-005710-71b3dda7eabf`
Grouped report: `Docs/researches/groups/group-005710-71b3dda7eabf_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_mm_e5m2_e4m3.c`
- Purpose: Mirrors the prior test for the reversed mixed FP8 format pair `e5m2 x e4m3`.
- Important symbols/config: Expects `llvm.riscv.sf.mm.e5m2.e4m3.i64.nxv64i8`; otherwise structure is identical.
- Dependencies/integration: Same overloaded header path and `+xsfmm32a8f` feature dependency.
- Risks/study notes: Operand format order is part of the intrinsic name; this file guards against collapsing both mixed-format variants into one lowering.
