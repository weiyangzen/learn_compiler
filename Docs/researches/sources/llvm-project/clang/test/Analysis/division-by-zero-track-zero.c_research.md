# Research: sources/llvm-project/clang/test/Analysis/division-by-zero-track-zero.c

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/division-by-zero-track-zero.c`
Text-diagnostic regression for algebraic zero tracking. After `p0` becomes known zero, `div = p0 * y` should be recorded as exact zero and explained that way in the final divide-by-zero report.
