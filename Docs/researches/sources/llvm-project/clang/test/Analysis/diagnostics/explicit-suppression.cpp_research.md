# Research: sources/llvm-project/clang/test/Analysis/diagnostics/explicit-suppression.cpp

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/diagnostics/explicit-suppression.cpp`
Tests explicit suppression of reports inside simulated C++ stdlib code. With `suppress-c++-stdlib=false`, `std::copy(I, E, (C*)0)` should expose a null-object call inside the system header; with suppression enabled, it should be hidden.
