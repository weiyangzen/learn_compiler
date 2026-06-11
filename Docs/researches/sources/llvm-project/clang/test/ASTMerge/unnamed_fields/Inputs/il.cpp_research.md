# Research: sources/llvm-project/clang/test/ASTMerge/unnamed_fields/Inputs/il.cpp

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/ASTMerge/unnamed_fields/Inputs/il.cpp`
Input TU creating a lambda that captures `X`, `Y`, and `Z`; the closure type will contain unnamed fields for captures. It exists to test import of anonymous capture fields and their synthesized layout.
