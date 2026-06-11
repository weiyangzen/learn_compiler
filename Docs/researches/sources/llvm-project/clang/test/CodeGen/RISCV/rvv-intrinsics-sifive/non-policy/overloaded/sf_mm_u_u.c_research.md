# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_mm_u_u.c

Source group: `group-005710-71b3dda7eabf`
Grouped report: `Docs/researches/groups/group-005710-71b3dda7eabf_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_mm_u_u.c`
- Purpose: Verifies unsigned-by-unsigned integer matrix-multiply lowering.
- Important symbols/config: Both operands are `vuint8m8_t`; expected LLVM name is `llvm.riscv.sf.mm.u.u.i64.nxv64i8.nxv64i8`.
- Dependencies/integration: Same `+xsfmm32a8i` path and overloaded header dependency.
- Risks/study notes: Together with the prior three files, this checks that signedness is preserved only in intrinsic naming, not in the raw LLVM element type.
