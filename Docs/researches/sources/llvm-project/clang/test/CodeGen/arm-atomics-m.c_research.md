# Research: sources/llvm-project/clang/test/CodeGen/arm-atomics-m.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-atomics-m.c`
Purpose: verifies `__atomic_*` builtins on Thumbv7-M/Cortex-M3 lower to LLVM atomicrmw/load/store IR for both 32-bit and 64-bit objects. Important symbols/config: globals `i/l`, enum `memory_order`, function `test_presence`; integration is builtin lowering to target-independent LLVM atomics on a microcontroller target. Risks/study notes: 64-bit alignment and legality on M-profile are the key stress points.
