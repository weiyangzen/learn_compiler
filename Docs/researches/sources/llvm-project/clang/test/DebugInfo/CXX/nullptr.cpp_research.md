# Research: sources/llvm-project/clang/test/DebugInfo/CXX/nullptr.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/nullptr.cpp`
Minimal check that `decltype(nullptr)` maps to `DW_TAG_unspecified_type` named `decltype(nullptr)`. This guards correct type spelling for a fundamental C++11 type that is not a pointer or integer.
