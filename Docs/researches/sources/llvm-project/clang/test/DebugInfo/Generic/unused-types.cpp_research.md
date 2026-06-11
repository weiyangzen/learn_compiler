# Research: sources/llvm-project/clang/test/DebugInfo/Generic/unused-types.cpp

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/unused-types.cpp`
Purpose: C++ analog for unused typedef/class/enum-class retention under `unused-types`. Important symbols are alias `foo`, class `bar`, enum class `baz`, local class `y`, local enum class `z`, and negative `unused_*` declarations. Integration is retained-types policy in C++; risk is similar to the C variant.
