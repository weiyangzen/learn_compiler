# Research: sources/llvm-project/clang/test/Sema/arm_inline_asm_constraints.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/arm_inline_asm_constraints.c`
Comprehensive ARM/Thumb inline-asm constraint test matrix. Across `armv6/armv7/thumbv6/thumbv7`, it validates immediate constraints (`j/I/J/K/L/M/N/O`), low/high GPR constraints (`l/h`), relocatable constant `s`, and FP/SIMD register constraints (`w/x/t`). This file is a primary reference for target-dependent constraint semantics and how diagnostics vary by sub-architecture.
