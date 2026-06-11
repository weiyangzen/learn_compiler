# Research: sources/llvm-project/clang/test/AST/constexpr-lambda-diagnostic.cpp

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/constexpr-lambda-diagnostic.cpp`
Diagnostic regression for constexpr lambdas that fail constant evaluation. It checks note stacks for unnamed, nested, named, undeclared, and parameterized lambdas, both with the default and experimental constant interpreter; role is user-facing diagnostic quality rather than AST structure.
