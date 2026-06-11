# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_mm_e5m2_e5m2.c

Source group: `group-005710-71b3dda7eabf`
Grouped report: `Docs/researches/groups/group-005710-71b3dda7eabf_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_mm_e5m2_e5m2.c`
- Purpose: Checks overloaded matrix-multiply lowering for `e5m2 x e5m2`.
- Important symbols/config: Expects `llvm.riscv.sf.mm.e5m2.e5m2.i64.nxv64i8` with byte-vector operands and width immediate `4`.
- Dependencies/integration: Same SiFive matrix-multiply path as other FP8 files.
- Risks/study notes: Together with the three adjacent files, this forms a minimal name-resolution matrix for FP8 format combinations.
