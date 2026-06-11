# Research: sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/non-overloaded/sf_vqmacc_2x8x2.c

Source group: `group-005715-c73a1c56bac5`
Grouped report: `Docs/researches/groups/group-005715-c73a1c56bac5_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/non-overloaded/sf_vqmacc_2x8x2.c`
Purpose: policy-aware non-overloaded signed quad MAC tests for shape `2x8x2`.

Important symbols/configuration:
- `_tu` wrappers explicitly preserve destination.
- Expected intrinsic is `llvm.riscv.sf.vqmacc.2x8x2.*` with policy immediate `2`.

Dependencies/integration role:
- Confirms policy variants of tensor-style integer MACs reuse the same intrinsic family with different policy encoding.

Risks:
- Only the last immediate differs from non-policy, so regressions are easy to miss without FileCheck.

Study notes:
- This file is structurally identical to the overloaded non-policy version except for wrapper names and policy immediate.
