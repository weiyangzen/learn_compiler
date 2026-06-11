# Research: sources/llvm-project/clang/test/Modules/Inputs/template-specialization-visibility/b.h

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/template-specialization-visibility/b.h`
Purpose: consumes declarations from `a.h` via `S<int>*`, `T<int>::S*`, `T<int>::E`. Role: checks visibility before definitions are imported. Risk: all uses are incomplete-type tolerant.
