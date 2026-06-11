# Research: sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/CallbacksUnaryOperator.cpp

Source group: `group-006129-4088d5f0924a`
Grouped report: `Docs/researches/groups/group-006129-4088d5f0924a_research.md`

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/CallbacksUnaryOperator.cpp`
Purpose: callback-order coverage for `UnaryOperator`. Key symbols: overrides for `TraverseUnaryOperator` and `WalkUpFromUnaryOperator`. Deps: `CallbacksCommon.h`. Role: ensures unary-expression traversal follows the same callback sequencing model as other expression families. Risks/study notes: single `-2` case isolates ordering without extra syntax noise.
