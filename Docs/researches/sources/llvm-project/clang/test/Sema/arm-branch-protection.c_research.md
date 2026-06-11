# Research: sources/llvm-project/clang/test/Sema/arm-branch-protection.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/arm-branch-protection.c`
Positive acceptance test for valid branch-protection strings across Cortex-M55/M33/M3/M4 target attributes. It ensures `bti`, `pac-ret`, combined, and `+leaf` forms are all accepted under supported architectures. Integration role is a no-diagnostics matrix for architecture gating.
