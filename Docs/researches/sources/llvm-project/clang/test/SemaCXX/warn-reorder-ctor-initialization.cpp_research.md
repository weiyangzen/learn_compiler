# Research: sources/llvm-project/clang/test/SemaCXX/warn-reorder-ctor-initialization.cpp

Source group: `group-006082-5406baa9b008`
Grouped report: `Docs/researches/groups/group-006082-5406baa9b008_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-reorder-ctor-initialization.cpp`
Purpose: checks `-Wreorder` for constructor initializer order mismatches among bases, fields, virtual bases, and anonymous-union members. It covers classic field reorder cases, diamonds, private virtual bases, templated constructors, and anonymous struct/union storage; integration is declaration-order modeling in initializer diagnostics.
