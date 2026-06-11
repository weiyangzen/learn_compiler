# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_vtmv_v_t.c

Source group: `group-005710-71b3dda7eabf`
Grouped report: `Docs/researches/groups/group-005710-71b3dda7eabf_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_vtmv_v_t.c`
- Purpose: CodeGen test for non-overloaded `__riscv_sf_vtmv_v_t_*` intrinsics that materialize RVV vectors from a tile/transpose source selector `tss`.
- Important symbols/config: One wrapper per lane type (`bf16m8`, `f16m8`, `f32m8`, `f64m8`, signed/unsigned integer `m8`). `RUN` enables `+xsfmmbase`, `+zvfhmin`, `+zvfbfmin`, `+zve64d`; `FileCheck` matches the exact `llvm.riscv.sf.vtmv.v.t.*` intrinsic and scalable vector shape.
- Dependencies/integration: Depends on `<sifive_vector.h>` exposing typed builtin names; validates Clang builtin lowering into LLVM RISC-V SiFive intrinsics for matrix/tile-vector movement.
- Risks/study notes: Signed and unsigned cases intentionally lower to the same LLVM vector element type where bit-patterns match; regressions here are mostly mangling/type-selection mistakes or missing feature gating for bf16/f16/f64 coverage.
