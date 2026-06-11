# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfnmadd-out-of-range.c

Source group: `group-005707-a5e7af484d53`
Grouped report: `Docs/researches/groups/group-005707-a5e7af484d53_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfnmadd-out-of-range.c`
Purpose: validates RM diagnostics for fused negative multiply-add intrinsics. It is another mnemonic sibling in the fused FP immediate-check suite.

Important symbols/configuration: tested names are `__riscv_vfnmadd_*_f32m1_rm*`, all intentionally using RM `5` outside valid `[0, 4]`. The same vv/vf and suffix matrix is exercised.

Dependencies/integration role: helps ensure no negative fused mnemonic was missed in generated semantic metadata. It is part of broad, systematic frontend regression coverage.

Risks/study notes: the visible code does not differentiate backend behavior, only API validation. The file is best treated as completeness coverage for the generated interface set.
