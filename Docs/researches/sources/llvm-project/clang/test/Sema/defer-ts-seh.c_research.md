# Research: sources/llvm-project/clang/test/Sema/defer-ts-seh.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/defer-ts-seh.c`
C23 + `-fdefer-ts` + MS compatibility test for `_Defer` interaction with SEH `__try/__finally` and `__leave`. `f` contains the two core cases: direct `__leave` from defer should error, nested SEH inside defer should be fine. Integration role is cross-feature control-flow validation; risk is feature instability because both defer TS and SEH are extension-heavy.
