# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_vtmv_t_v.c

Source group: `group-005710-71b3dda7eabf`
Grouped report: `Docs/researches/groups/group-005710-71b3dda7eabf_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_vtmv_t_v.c`
- Purpose: Tests overloaded tile-move from RVV vector into tile state, the inverse direction of `sf_vtmv_v_t`.
- Important symbols/config: One wrapper per `m8` vector type across bf16/f16/f32/f64 and signed/unsigned integers; all call overloaded `__riscv_sf_vtmv_t_v`. Checks target `llvm.riscv.sf.vtmv.t.v.*`.
- Dependencies/integration: Same features as the non-overloaded counterpart: `+xsfmmbase`, `+zvfhmin`, `+zvfbfmin`, `+zve64d`.
- Risks/study notes: Since signed and unsigned integers again share raw LLVM element types, the frontend overload table is the main thing being exercised.
