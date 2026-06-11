# Research: sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/overloaded/sf_vqmaccu_4x8x4.c

Source group: `group-005715-c73a1c56bac5`
Grouped report: `Docs/researches/groups/group-005715-c73a1c56bac5_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/overloaded/sf_vqmaccu_4x8x4.c`
Purpose: unsigned/unsigned overloaded quad MAC tests for shape `4x8x4`.

Important symbols/configuration:
- Requires `+xsfvqmaccqoq`.
- Verifies `llvm.riscv.sf.vqmaccu.4x8x4.*`, policy immediate `3`.

Dependencies/integration role:
- Completes the non-policy overloaded `vqmacc*` signedness/shape matrix.

Risks:
- Near-duplicate structure makes regeneration and review error-prone.

Study notes:
- The file is mostly a type-dispatch regression test, not a semantic execution test.
