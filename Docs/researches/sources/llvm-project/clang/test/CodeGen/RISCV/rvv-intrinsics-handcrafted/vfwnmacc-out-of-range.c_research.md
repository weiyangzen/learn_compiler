# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfwnmacc-out-of-range.c

Source group: `group-005708-0a4de85fed5f`
Grouped report: `Docs/researches/groups/group-005708-0a4de85fed5f_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfwnmacc-out-of-range.c`
Purpose: verifies RM immediate range checking for widening negative multiply-accumulate (`vfwnmacc`). Important symbols/config: `__riscv_vfwnmacc_{vv,vf}_f32m1_rm` and all policy forms. Dependencies/integration: complements other widening fused-op negative tests to cover sign-negated accumulation forms. Risks/study notes: same test shape across families makes omissions easy to spot but also makes exact-diagnostic churn expensive.
