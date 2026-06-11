# Research: sources/llvm-project/clang/test/Sema/arm-neon-target.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/arm-neon-target.c`
Per-function target-attribute gating test for NEON intrinsics. Positive functions use `target("dotprod")`, `fullfp16`, `i8mm`, `bf16`, `v8.1a`, and `v8.3a,fullfp16`; `undefined(...)` calls the same intrinsics without those features and expects missing-feature diagnostics. Study note: this file is a concise reference for which NEON intrinsics are guarded by which feature bits.
