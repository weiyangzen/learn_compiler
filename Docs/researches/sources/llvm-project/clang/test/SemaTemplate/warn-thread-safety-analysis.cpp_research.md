# Research: sources/llvm-project/clang/test/SemaTemplate/warn-thread-safety-analysis.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/warn-thread-safety-analysis.cpp`
Purpose: verifies thread-safety attributes propagate through instantiated member templates. `A::bar<T>` requires both mutexes and calls `foo`; `f()` checks warnings after unlocking one or both mutexes. Integration role is analysis+template interaction, not core Sema.
