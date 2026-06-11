# Research: sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/non-overloaded/sf_vqmacc_4x8x4.c

Source group: `group-005715-c73a1c56bac5`
Grouped report: `Docs/researches/groups/group-005715-c73a1c56bac5_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/non-overloaded/sf_vqmacc_4x8x4.c`
Purpose: policy-aware signed quad MAC tests for shape `4x8x4`.

Important symbols/configuration:
- Requires `+xsfvqmaccqoq`.
- `_tu` wrappers lower to `llvm.riscv.sf.vqmacc.4x8x4.*` with final immediate `2`.

Dependencies/integration role:
- Pins the policy-specific ABI for the alternate quad-MAC tensor shape.

Risks:
- Same one-immediate delta from non-policy; backend policy encoding changes would ripple widely.

Study notes:
- Good minimal example of how policy support is added to explicit non-overloaded wrappers.
