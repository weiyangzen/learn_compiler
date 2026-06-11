# Research: sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/overloaded/sf_vqmaccu_2x8x2.c

Source group: `group-005715-c73a1c56bac5`
Grouped report: `Docs/researches/groups/group-005715-c73a1c56bac5_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/overloaded/sf_vqmaccu_2x8x2.c`
Purpose: overloaded non-policy unsigned/unsigned quad MAC coverage for shape `2x8x2`.

Important symbols/configuration:
- Uses `__riscv_sf_vqmaccu_2x8x2(...)`.
- Checks `llvm.riscv.sf.vqmaccu.2x8x2.*` with trailing `3`.

Dependencies/integration role:
- Ensures unsigned input vector typedefs still lower to the correct intrinsic despite identical IR element bitwidths.

Risks:
- Same “all operands are `i8` in IR” ambiguity; only intrinsic symbol spelling differentiates semantics.

Study notes:
- Good contrast case for `sf_vqmaccsu_*` and `sf_vqmaccus_*`.
