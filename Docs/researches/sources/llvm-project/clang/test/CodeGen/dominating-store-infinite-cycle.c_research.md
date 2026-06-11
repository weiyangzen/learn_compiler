# Research: sources/llvm-project/clang/test/CodeGen/dominating-store-infinite-cycle.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/dominating-store-infinite-cycle.c`
Purpose: regression for a codegen hang with multiple infinite goto cycles. Symbol `main` and global `a` are enough; integration role is CFG robustness, with study focus on IR formation despite unreachable cyclic regions.
