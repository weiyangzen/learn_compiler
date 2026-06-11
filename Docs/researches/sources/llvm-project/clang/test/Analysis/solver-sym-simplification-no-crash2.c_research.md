# Research: sources/llvm-project/clang/test/Analysis/solver-sym-simplification-no-crash2.c

Source group: `group-005046-e97b1e3cfdb4`
Grouped report: `Docs/researches/groups/group-005046-e97b1e3cfdb4_research.md`

## `sources/llvm-project/clang/test/Analysis/solver-sym-simplification-no-crash2.c`
Purpose: another crash-only regression from a referenced bug, covering divisions and comparisons on expressions derived from symbolic arithmetic. Important symbols are globals `a,b,c,d` and function `f()`. Integration role is solver robustness on combined multiplication/division simplification.
