# Research: sources/llvm-project/clang/test/ASTMerge/init-ctors/test.cpp

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/ASTMerge/init-ctors/test.cpp`
Harness importing the initializer-heavy classes and constructing `A a(0)` inside `B::method_1`. This validates that imported ctor-init structures survive sufficiently for semantic use.
