# Research: sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/non-overloaded/sf_vqmaccsu_4x8x4.c

Source group: `group-005715-c73a1c56bac5`
Grouped report: `Docs/researches/groups/group-005715-c73a1c56bac5_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/non-overloaded/sf_vqmaccsu_4x8x4.c`
Purpose: policy-aware mixed signed/unsigned quad MAC tests for shape `4x8x4`.

Important symbols/configuration:
- Requires `+xsfvqmaccqoq`.
- Checks `llvm.riscv.sf.vqmaccsu.4x8x4.*` with policy immediate `2`.

Dependencies/integration role:
- Extends `su` policy validation to the second tensor shape.

Risks:
- Confusion with `us` variant remains the main semantic risk.

Study notes:
- The family naming matrix is more important here than the function bodies, which are all single-call wrappers.
