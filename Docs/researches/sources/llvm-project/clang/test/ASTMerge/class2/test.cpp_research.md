# Research: sources/llvm-project/clang/test/ASTMerge/class2/test.cpp

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/ASTMerge/class2/test.cpp`
Harness that imports `class3.cpp` and defines friend `C3` accessing private member `C2::x`. Expected-no-diagnostics means the merge must preserve friend relationships and private access semantics across TUs.
