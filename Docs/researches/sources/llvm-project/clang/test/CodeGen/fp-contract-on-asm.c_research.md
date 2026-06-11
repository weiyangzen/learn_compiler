# Research: sources/llvm-project/clang/test/CodeGen/fp-contract-on-asm.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/fp-contract-on-asm.c`
Purpose: backend-visible test that `#pragma STDC FP_CONTRACT ON` enables fused multiply-add assembly on AArch64, while default code stays split. Functions `fma_test1` and `fma_test2` are small but directly validate machine-code consequences of frontend FP contract state.
