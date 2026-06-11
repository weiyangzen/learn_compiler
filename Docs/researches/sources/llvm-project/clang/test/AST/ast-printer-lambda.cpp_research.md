# Research: sources/llvm-project/clang/test/AST/ast-printer-lambda.cpp

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/ast-printer-lambda.cpp`
Regression for lambda capture-list printing in C++17. It enumerates plain captures, defaults, init-captures, pack captures, `this`, and body printing inside `S::test1`; this is valuable because lambda syntax has many printing corner cases, especially mixed pack/init capture forms.
