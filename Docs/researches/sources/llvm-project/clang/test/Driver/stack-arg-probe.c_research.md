# Research: sources/llvm-project/clang/test/Driver/stack-arg-probe.c

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/stack-arg-probe.c`
Purpose: ensures `-mstack-arg-probe` and `-mno-stack-arg-probe` obey last-option-wins behavior. The test only checks presence/absence of `-mno-stack-arg-probe` in forwarded arguments, so its integration role is straightforward flag state management. Risk: narrow but useful for Windows-style probing semantics.
