# Research: sources/llvm-project/clang/test/CodeGen/branch-on-bool.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/branch-on-bool.c`
Purpose: regression that short-circuit boolean control flow does not create an unnecessary PHI when branching on `a && b`. `fold_if` simply dispatches to `foo` or `bar`, and FileCheck bans `phi`. Integration role: keeps frontend CFG generation for boolean branches clean. Risk/study note: minimalist quality check.
