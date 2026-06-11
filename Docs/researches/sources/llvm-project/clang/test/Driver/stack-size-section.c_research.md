# Research: sources/llvm-project/clang/test/Driver/stack-size-section.c

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/stack-size-section.c`
Purpose: tests `-fstack-size-section` forwarding and its LTO plugin equivalent `-plugin-opt=-stack-size-section`, including PS4/PS5 quirks and last-option-wins toggling. Integration role is making stack-size metadata emission survive both direct compilation and LTO link flows. Risk: split between cc1 and plugin paths, so one side can regress independently.
