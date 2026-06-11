# Research: sources/llvm-project/clang/test/Analysis/double-ranges-bug.c

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/double-ranges-bug.c`
No-diagnostic regression for range reasoning over values loaded from an externally filled array and converted to `double`. The risk was analyzer instability, not a missed bug.
