# Research: sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/overloaded/sf_vqmacc_4x8x4.c

Source group: `group-005715-c73a1c56bac5`
Grouped report: `Docs/researches/groups/group-005715-c73a1c56bac5_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/overloaded/sf_vqmacc_4x8x4.c`
Purpose: overloaded non-policy signed quad multiply-accumulate coverage for shape `4x8x4`.

Important symbols/configuration:
- Requires `+xsfvqmaccqoq`.
- Lowers to `llvm.riscv.sf.vqmacc.4x8x4.*`; expected policy immediate is `3`.

Dependencies/integration role:
- Similar to the previous file, but tests a different fixed-width operand pattern and corresponding intrinsic namespace.

Risks:
- The smaller `vs2` LMUL at low output widths (`vint8mf2_t`) makes type-ratio bugs likely.
- Because naming is close to `2x8x2`, extension dispatch errors are possible.

Study notes:
- Compare result/operand LMUL progression against `2x8x2`; the scaling differs even though the API pattern is identical.
