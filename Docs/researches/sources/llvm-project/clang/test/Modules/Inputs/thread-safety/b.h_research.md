# Research: sources/llvm-project/clang/test/Modules/Inputs/thread-safety/b.h

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/thread-safety/b.h`
Purpose: defines `X` guarded by `mutex m` and `guarded_by(m)` field `n`. Dependency: `a.h`. Role: tests deserialization of thread-safety annotations on members. Risk: `f()` only declared.
