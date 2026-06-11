# Research: sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/overloaded/sf_vqmaccsu_2x8x2.c

Source group: `group-005715-c73a1c56bac5`
Grouped report: `Docs/researches/groups/group-005715-c73a1c56bac5_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/overloaded/sf_vqmaccsu_2x8x2.c`
Purpose: overloaded non-policy mixed signed/unsigned quad MAC tests (`signed vs1`, `unsigned vs2`) for shape `2x8x2`.

Important symbols/configuration:
- Uses `__riscv_sf_vqmaccsu_2x8x2(...)`.
- Checks `llvm.riscv.sf.vqmaccsu.2x8x2.*` with policy immediate `3`.

Dependencies/integration role:
- Verifies signedness-sensitive overload selection in addition to width/LMUL matching.

Risks:
- Signedness bugs are easy to miss in IR because both operands are still `i8` vectors; only intrinsic name and C types distinguish them.

Study notes:
- The `su` suffix is the only visible signedness clue in lowered IR.
