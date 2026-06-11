# Research: sources/llvm-project/clang/test/SemaCXX/no-warn-thread-safety-analysis.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/no-warn-thread-safety-analysis.cpp`
Parallel smoke test for thread-safety warnings under C++11 and C++17, with and without `USE_CAPABILITY`. The code is trivial on purpose so any emitted warning is a regression in analysis setup. Integration target is warning-driver / analysis interaction, not semantics.
