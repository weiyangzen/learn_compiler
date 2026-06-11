# Research: sources/llvm-project/clang/test/Sema/arm-microsoft-intrinsics.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/arm-microsoft-intrinsics.c`
MS extension intrinsic immediate-check test for ARM. `_MoveFromCoprocessor` and `_MoveToCoprocessor` require certain operands to be constant integers, and this file asserts those diagnostics. Integration is with Microsoft intrinsic wrappers over ARM builtin forms.
