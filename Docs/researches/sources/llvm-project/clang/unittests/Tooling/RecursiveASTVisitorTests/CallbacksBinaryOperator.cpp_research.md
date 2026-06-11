# Research: sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/CallbacksBinaryOperator.cpp

Source group: `group-006129-4088d5f0924a`
Grouped report: `Docs/researches/groups/group-006129-4088d5f0924a_research.md`

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/CallbacksBinaryOperator.cpp`
Purpose: callback-order matrix for `BinaryOperator`. Key symbols: local `RecordingVisitor` variants overriding `TraverseBinaryOperator`, `WalkUpFromStmt`, `WalkUpFromExpr`, `WalkUpFromBinaryOperator`, and helper `visitorCallbackLogEqual`. Deps: `CallbacksCommon.h`. Role: defines exact callback nesting for preorder and postorder traversal when custom traverse/walk-up hooks exist. Risks/study notes: these logs are fragile by design and act as executable documentation for RAV callback protocol.
