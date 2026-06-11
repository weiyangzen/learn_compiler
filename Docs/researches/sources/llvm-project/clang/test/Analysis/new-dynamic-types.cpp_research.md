# Research: sources/llvm-project/clang/test/Analysis/new-dynamic-types.cpp

Source group: `group-005043-00b9b1edf079`
Grouped report: `Docs/researches/groups/group-005043-00b9b1edf079_research.md`

## `sources/llvm-project/clang/test/Analysis/new-dynamic-types.cpp`
Purpose: no-crash coverage for placement new changing the dynamic type of storage and subsequent virtual dispatch. Important symbols are `B`, `D`, placement `operator new(size_t, void*)`, and calls through `B`; integration role is dynamic-type robustness rather than UB diagnosis. Risk/study note: `test_ub` is explicitly “weird” and currently accepted without warning.
