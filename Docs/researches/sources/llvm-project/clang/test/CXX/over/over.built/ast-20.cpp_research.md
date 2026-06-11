# Research: sources/llvm-project/clang/test/CXX/over/over.built/ast-20.cpp

Source group: `group-005097-a82a4b4e9050`
Grouped report: `Docs/researches/groups/group-005097-a82a4b4e9050_research.md`

## `sources/llvm-project/clang/test/CXX/over/over.built/ast-20.cpp`
Purpose: AST-dump check that dependent pointer `<=>` expressions remain modeled as dependent `BinaryOperator` nodes. Config is `-std=c++20 -ast-dump` with FileCheck. Integration/risk: frontend AST shape, not diagnostics.
