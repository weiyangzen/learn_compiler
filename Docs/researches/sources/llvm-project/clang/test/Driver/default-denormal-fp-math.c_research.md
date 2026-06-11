# Research: sources/llvm-project/clang/test/Driver/default-denormal-fp-math.c

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/default-denormal-fp-math.c`
Purpose: checks target defaults for denormal FP math, showing most targets omit the flag while PS4 defaults to `preserve-sign`. Role: target-default floating-point semantic contract. Risk: backend default changes could surface as driver regressions.
