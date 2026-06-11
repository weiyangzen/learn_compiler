# Research: sources/llvm-project/clang/test/CodeGen/fp-atomic-ops.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/fp-atomic-ops.c`
Purpose: verifies `__atomic_fetch_add/sub` on floating-point pointers lower to `atomicrmw fadd/fsub` when the target supports them. Function `test` covers float and optionally double across several targets; risk is target capability mismatches for FP atomics.
