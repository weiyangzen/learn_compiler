# Research: sources/llvm-project/clang/test/CodeGen/AArch64/atomic-ops-float-check-minmax.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/atomic-ops-float-check-minmax.c`
Purpose: verifies new floating-point atomic min/max builtins lower to `atomicrmw fmax/fmin` plus `llvm.maxnum`/`llvm.minnum` post-processing for fetch semantics across `double`, `float`, `_Float16`, and `__bf16`. Important function is `test_minmax_postop`; integration is AArch64 atomic builtin lowering.
