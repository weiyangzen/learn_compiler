# Research: sources/llvm-project/clang/test/Analysis/inline2.c

Source group: `group-005041-5a5a3e3c43a4`
Grouped report: `Docs/researches/groups/group-005041-5a5a3e3c43a4_research.md`

## `sources/llvm-project/clang/test/Analysis/inline2.c`
Purpose: regression for liveness bookkeeping when an inlined callee has an unused parameter. Important symbols are `f1(int a)` and caller `f2`; the comment explains the previous failure in `RemoveDeadBindings()` querying parameter liveness. Dependency is just the core checker. Study note: this is an analyzer-engine invariant test around environment/live-variables synchronization.
