# Research: sources/llvm-project/clang/test/AST/ast-dump-cxx20-reversed-operator.cpp

Source group: `group-005014-167549e6fa97`
Grouped report: `Docs/researches/groups/group-005014-167549e6fa97_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-cxx20-reversed-operator.cpp`
Purpose: regression test for source ranges on rewritten C++20 reversed operators. `bool x = A{} != B{};` should become a `CXXRewrittenBinaryOperator` with inner `UnaryOperator '!'` and `CXXOperatorCallExpr '=='`, but the dumped source ranges must remain in original source order. Integration is rewritten-operator AST synthesis; risk is subtle range inversion bugs rather than semantic failure.
