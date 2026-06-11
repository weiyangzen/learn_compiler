# Research: sources/llvm-project/clang/test/CodeGen/2005-06-15-ExpandGotoInternalProblem.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2005-06-15-ExpandGotoInternalProblem.c`
Purpose: regression for control-flow simplification on a loop with unreachable assignment after `break`. Key code is the `for` loop inside `foo`; integration includes running `opt -O3` after emission, so this guards optimizer-valid IR too.
