# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_mm_s_s.c

Source group: `group-005710-71b3dda7eabf`
Grouped report: `Docs/researches/groups/group-005710-71b3dda7eabf_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_mm_s_s.c`
- Purpose: Verifies signed-by-signed integer matrix-multiply lowering.
- Important symbols/config: Wrapper uses `vint8m8_t` for both operands and lowers to `llvm.riscv.sf.mm.s.s.i64.nxv64i8.nxv64i8` with width immediate `4`.
- Dependencies/integration: Needs `+xsfmm32a8i`; tests overloaded dispatch based on signed element type.
- Risks/study notes: The duplicated `nxv64i8` fragments in the LLVM name make this a good place to catch signature/mangling drift.
