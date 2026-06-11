# Research: sources/llvm-project/clang/test/Modules/Inputs/thread-safety/c.h

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/thread-safety/c.h`
Purpose: same `X` plus inline annotated `unlock(X&)`. Dependency: `a.h`. Role: adds function-level lock attribute to previous structure test. Risk: annotation correctness, not runtime logic, is the focus.
