# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_mm_s_u.c

Source group: `group-005710-71b3dda7eabf`
Grouped report: `Docs/researches/groups/group-005710-71b3dda7eabf_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_mm_s_u.c`
- Purpose: Verifies mixed signed/unsigned integer matrix-multiply lowering.
- Important symbols/config: `vint8m8_t` × `vuint8m8_t` lowers to `llvm.riscv.sf.mm.s.u.i64.nxv64i8.nxv64i8`.
- Dependencies/integration: Same `+xsfmm32a8i` dependency; overloaded resolution is driven by C type signedness.
- Risks/study notes: Since the carrier LLVM vector type is still `i8`, this file specifically guards C front-end type-based intrinsic selection.
