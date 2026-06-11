# Research: sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/overloaded/sf_vqmacc_2x8x2.c

Source group: `group-005715-c73a1c56bac5`
Grouped report: `Docs/researches/groups/group-005715-c73a1c56bac5_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/overloaded/sf_vqmacc_2x8x2.c`
Purpose: overloaded non-policy tests for signed quad multiply-accumulate shape `2x8x2`.

Important symbols/configuration:
- Requires `+xsfvqmaccdod`.
- `__riscv_sf_vqmacc_2x8x2(...)` lowers to `llvm.riscv.sf.vqmacc.2x8x2.*` with trailing policy immediate `3`.

Dependencies/integration role:
- Checks overloaded mapping from `vint8*` operands into widened `vint32*` accumulation results.

Risks:
- Operand width scaling is nontrivial: a fixed `vint8m1_t vs1` combines with varying `vs2` LMUL to produce varying `vint32` LMUL outputs.
- Extension-specific intrinsic names (`dod`) are only visible in target features, so backend/header mismatches can be subtle.

Study notes:
- This and the `4x8x4` file form a matched pair for two tensor shapes.
