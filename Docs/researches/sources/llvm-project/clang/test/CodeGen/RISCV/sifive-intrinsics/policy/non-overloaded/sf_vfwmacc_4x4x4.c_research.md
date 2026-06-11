# Research: sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/non-overloaded/sf_vfwmacc_4x4x4.c

Source group: `group-005715-c73a1c56bac5`
Grouped report: `Docs/researches/groups/group-005715-c73a1c56bac5_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/non-overloaded/sf_vfwmacc_4x4x4.c`
Purpose: policy-aware non-overloaded BF16 widening MAC tests.

Important symbols/configuration:
- Uses `_tu` wrappers such as `__riscv_sf_vfwmacc_4x4x4_f32mf2_tu`.
- Expected intrinsic calls are the same as non-policy, but trailing policy immediate changes from `3` to `2`.

Dependencies/integration role:
- Verifies that policy-aware versions preserve the old accumulator (`vd`) and encode tail-undisturbed behavior correctly.

Risks:
- Function names are slightly inconsistent in labels vs wrapper suffixes (`test_*_f32m1` but calling `_tu` wrapper), so careful reading is required.
- BF16 feature gating remains a prerequisite.

Study notes:
- Here the policy change is visible only in the final immediate; operand lists otherwise match non-policy tests.
