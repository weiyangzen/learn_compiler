# Research: sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/non-overloaded/sf_vqmaccsu_2x8x2.c

Source group: `group-005715-c73a1c56bac5`
Grouped report: `Docs/researches/groups/group-005715-c73a1c56bac5_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/non-overloaded/sf_vqmaccsu_2x8x2.c`
Purpose: policy-aware non-overloaded signed/unsigned quad MAC tests for shape `2x8x2`.

Important symbols/configuration:
- Uses explicit `_tu` wrappers and expects `llvm.riscv.sf.vqmaccsu.2x8x2.*` with immediate `2`.

Dependencies/integration role:
- Combines policy handling with mixed signedness dispatch.

Risks:
- Signedness remains encoded only in intrinsic naming, so generator bugs are easy to write and hard to spot manually.

Study notes:
- Same pattern as the non-policy `su` file, with policy immediate changed from `3` to `2`.
