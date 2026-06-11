# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfadd-out-of-range.c

Source group: `group-005707-a5e7af484d53`
Grouped report: `Docs/researches/groups/group-005707-a5e7af484d53_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfadd-out-of-range.c`
Purpose: negative tests for floating-point add intrinsics with explicit rounding-mode operands. It verifies that invalid RM values are rejected across vv/vf and policy/mask variants.

Important symbols/configuration: functions use `__riscv_vfadd_*_f32m1_rm*` with illegal RM `5`, and the diagnostic range is `[0, 4]`. The tested types are `vfloat32m1_t`, scalar `float`, and `vbool32_t`.

Dependencies/integration role: this is frontend validation for FP intrinsics whose APIs expose RM explicitly, unlike integer families using `[0,3]` immediates. It helps ensure the header and builtin metadata agree on FP rounding encoding.

Risks/study notes: this pattern recurs across many FP files below; the main study point is that FP RM validation uses a different bound from integer averaging/shift-style immediates.
