# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vmulhsu-eew64.c

Source group: `group-005708-0a4de85fed5f`
Grouped report: `Docs/researches/groups/group-005708-0a4de85fed5f_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vmulhsu-eew64.c`
Purpose: explicit-builtin version of 64-bit `vmulhsu` tests. Important symbols/config: named intrinsics `__riscv_vmulhsu_{vv,vx}_i64m*` and masked forms lower to the same `llvm.riscv.vmulhsu*` IR as the overloaded file. Dependencies/integration: protects direct header spellings for mixed signedness multiplication. Risks/study notes: parallel maintenance with the overloaded variant is necessary; differences would likely reveal header-generation inconsistencies.
