# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_mm_e4m3_e4m3.c

Source group: `group-005710-71b3dda7eabf`
Grouped report: `Docs/researches/groups/group-005710-71b3dda7eabf_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_mm_e4m3_e4m3.c`
- Purpose: Checks overloaded FP8-style matrix-multiply builtin lowering for `e4m3 x e4m3`.
- Important symbols/config: Single wrapper `__riscv_sf_mm_e4m3_e4m3(0, vs2, vs1, tm, tn, tk)` with `vuint8m8_t` operands; `RUN` needs `+xsfmm32a8f`. LLVM target is `llvm.riscv.sf.mm.e4m3.e4m3.i64.nxv64i8`.
- Dependencies/integration: Uses `<sifive_vector.h>` overloaded interface; validates that byte-vector carrier types map to the FP8 matrix-multiply intrinsic.
- Risks/study notes: The test is sensitive to operand order and immediate width `4`; it does not validate numeric FP8 semantics, only ABI/lowering.
