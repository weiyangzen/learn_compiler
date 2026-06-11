# Research: sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/overloaded/sf_vqmaccus_2x8x2.c

Source group: `group-005715-c73a1c56bac5`
Grouped report: `Docs/researches/groups/group-005715-c73a1c56bac5_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/overloaded/sf_vqmaccus_2x8x2.c`
Purpose: overloaded non-policy mixed unsigned/signed quad MAC tests (`unsigned vs1`, `signed vs2`) for shape `2x8x2`.

Important symbols/configuration:
- Uses `__riscv_sf_vqmaccus_2x8x2(...)`.
- Expected intrinsic family is `llvm.riscv.sf.vqmaccus.2x8x2.*`, policy `3`.

Dependencies/integration role:
- Covers the opposite signedness polarity from `su`.

Risks:
- `su` vs `us` confusion is a classic generator/header risk; IR integer types alone do not disambiguate it.

Study notes:
- This file exists mainly to pin the header’s naming and overload routing.
