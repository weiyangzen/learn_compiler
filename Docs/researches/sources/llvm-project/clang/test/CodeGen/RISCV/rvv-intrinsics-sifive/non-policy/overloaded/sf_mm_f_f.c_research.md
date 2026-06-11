# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_mm_f_f.c

Source group: `group-005710-71b3dda7eabf`
Grouped report: `Docs/researches/groups/group-005710-71b3dda7eabf_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_mm_f_f.c`
- Purpose: Tests floating-point matrix-multiply overloads across f16/f32/f64 element sizes.
- Important symbols/config: `__riscv_sf_mm_f_f_w2` for `f16m8`, `__riscv_sf_mm_f_f_w1` for `f32m8` and `f64m8`; features combine `+xsfmm32a16f`, `+xsfmm32a32f`, `+xsfmm64a64f`, plus RVV float support. Checks target `llvm.riscv.sf.mm.f.f.i64.nxv{32f16,16f32,8f64}`.
- Dependencies/integration: Bridges overloaded header forms to width-specific LLVM intrinsics; shows that the width suffix is chosen per element size.
- Risks/study notes: Good reference for how scalable vector length changes with element width at the same `m8` LMUL.
