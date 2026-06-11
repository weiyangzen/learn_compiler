# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfwsub-out-of-range.c

Source group: `group-005708-0a4de85fed5f`
Grouped report: `Docs/researches/groups/group-005708-0a4de85fed5f_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfwsub-out-of-range.c`
Purpose: negative RM test for widening subtraction operations. Important symbols/config: covers `{vv,vf,wv,wf}` forms of `__riscv_vfwsub_*_f32m1_rm` with mask and all tail-policy variants; FP16 inputs widen to FP32 results or accumulators. Dependencies/integration: broad declaration-matrix coverage for widening subtract builtins. Risks/study notes: like `vfwadd`, valuable for catching mismatched operand ordering and policy suffix generation even though it only asserts one diagnostic.
