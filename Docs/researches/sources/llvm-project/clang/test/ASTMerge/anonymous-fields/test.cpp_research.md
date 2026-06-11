# Research: sources/llvm-project/clang/test/ASTMerge/anonymous-fields/test.cpp

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/ASTMerge/anonymous-fields/test.cpp`
Harness that emits PCH for both anonymous-field inputs and merges them into an object build expecting no diagnostics. Integration-wise it validates ODR/import handling of repeated anonymous record fields and their member references.
