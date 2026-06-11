# Research: sources/llvm-project/clang/test/ASTMerge/attr/testFormatAttr.cpp

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/ASTMerge/attr/testFormatAttr.cpp`
Merge harness for the format-attribute input; it just runs `-ast-dump`. No FileCheck means the goal is a smoke test that format attributes do not create unsupported AST nodes or import failures.
