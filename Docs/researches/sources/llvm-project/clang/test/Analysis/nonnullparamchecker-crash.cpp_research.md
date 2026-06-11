# Research: sources/llvm-project/clang/test/Analysis/nonnullparamchecker-crash.cpp

Source group: `group-005043-00b9b1edf079`
Grouped report: `Docs/researches/groups/group-005043-00b9b1edf079_research.md`

## `sources/llvm-project/clang/test/Analysis/nonnullparamchecker-crash.cpp`
Purpose: no-crash regression for nonnull-parameter checking through a lambda copied into heap storage and invoked. Important symbols are `decltype(lambda)` and heap allocation of the closure; integration role is stability of attribute checking around synthesized/lambda types.
