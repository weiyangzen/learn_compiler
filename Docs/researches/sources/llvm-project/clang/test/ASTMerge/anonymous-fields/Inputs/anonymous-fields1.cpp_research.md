# Research: sources/llvm-project/clang/test/ASTMerge/anonymous-fields/Inputs/anonymous-fields1.cpp

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/ASTMerge/anonymous-fields/Inputs/anonymous-fields1.cpp`
Input TU defining `class A` with two fields of distinct anonymous-struct types. Its role is to provide anonymous field layout/type identities for later AST merge, with the risk area being unnamed type matching.
