# Research: sources/llvm-project/clang/test/Analysis/solver-sym-simplification-with-proper-range-type.c

Source group: `group-005046-e97b1e3cfdb4`
Grouped report: `Docs/researches/groups/group-005046-e97b1e3cfdb4_research.md`

## `sources/llvm-project/clang/test/Analysis/solver-sym-simplification-with-proper-range-type.c`
Purpose: checks that when a symbol is simplified, the new range is typed according to the simplified symbol, not the pre-simplification casted expression. Important symbols are `a1`, `b1 = (unsigned)a1 + c`, and the assertion `a0 - b0 != 0`. Integration role is type-correct range assignment in equivalence tracking; risk is signed/unsigned confusion.
