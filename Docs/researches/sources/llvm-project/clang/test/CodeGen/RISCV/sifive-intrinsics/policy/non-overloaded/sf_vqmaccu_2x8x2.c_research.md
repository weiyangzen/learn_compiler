# Research: sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/non-overloaded/sf_vqmaccu_2x8x2.c

Source group: `group-005715-c73a1c56bac5`
Grouped report: `Docs/researches/groups/group-005715-c73a1c56bac5_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/non-overloaded/sf_vqmaccu_2x8x2.c`
Purpose: policy-aware unsigned/unsigned quad MAC tests for shape `2x8x2`.

Important symbols/configuration:
- Explicit `_tu` wrappers.
- Verifies `llvm.riscv.sf.vqmaccu.2x8x2.*` with trailing `2`.

Dependencies/integration role:
- Ensures unsigned tensor-MAC policy wrappers survive Clang builtin lowering unchanged except for policy encoding.

Risks:
- Same intrinsic-stem ambiguity as other signedness variants.

Study notes:
- This is the unsigned counterpart of policy `sf_vqmacc_2x8x2.c`.
