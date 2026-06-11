# Research: sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/non-overloaded/sf_vqmaccu_4x8x4.c

Source group: `group-005715-c73a1c56bac5`
Grouped report: `Docs/researches/groups/group-005715-c73a1c56bac5_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/non-overloaded/sf_vqmaccu_4x8x4.c`
Purpose: policy-aware unsigned/unsigned quad MAC tests for shape `4x8x4`.

Important symbols/configuration:
- Requires `+xsfvqmaccqoq`.
- Checks `llvm.riscv.sf.vqmaccu.4x8x4.*` with policy immediate `2`.

Dependencies/integration role:
- Completes the policy-aware `vqmacc*` signedness/shape matrix in this subset.

Risks:
- Like all these files, it is mostly generator output; maintenance quality depends on keeping naming, feature flags, and final immediates synchronized.

Study notes:
- Across the `vqmacc*` policy files, the stable rule is: explicit `_tu` wrappers preserve `vd` and encode policy as `2`.
