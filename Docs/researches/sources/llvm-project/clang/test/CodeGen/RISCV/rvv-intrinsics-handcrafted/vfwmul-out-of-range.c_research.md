# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfwmul-out-of-range.c

Source group: `group-005708-0a4de85fed5f`
Grouped report: `Docs/researches/groups/group-005708-0a4de85fed5f_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfwmul-out-of-range.c`
Purpose: negative RM validation for widening multiply. Important symbols/config: `__riscv_vfwmul_{vv,vf}_f32m1_rm` with masked and tail-policy variants; FP16 inputs widen to FP32 output. Dependencies/integration: ensures RM constraints survive on non-accumulating widening ops as well. Risks/study notes: mostly declaration-table coverage; no checks for successful lowering or numerical semantics.
