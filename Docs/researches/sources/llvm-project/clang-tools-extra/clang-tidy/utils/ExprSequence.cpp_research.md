# Research: sources/llvm-project/clang-tools-extra/clang-tidy/utils/ExprSequence.cpp

## Purpose
Implements simplified expression sequencing analysis within a CFG context, primarily to reason about possible evaluation order for clang-tidy checks such as use-after-move diagnostics.

## Important APIs/Data Structures
Implements `ExprSequence` and `StmtToBlockMap`. Internal helpers include `getParentStmts`, `isDescendantOrEqual`, `isDescendantOfArgs`, and `getAllInitListForms`. `ExprSequence` stores an AST context, root statement, and a synthetic-statement source map from the CFG.

## Control Flow
`inSequence(Before, After)` resolves synthetic CFG statements, checks whether `After` lies inside any known sequenced successor of `Before`, handles C++17 callee-before-arguments and a special member-call object-use case, then recursively walks parents. `getSequenceSuccessor` encodes sequencing between siblings in comma operators, initializer lists, list constructors, compound statements, declaration initializers, range-for loop variable/body, and init/condition parts of `if`, `switch`, and `while`. `StmtToBlockMap` records CFG statement-to-block ownership and climbs parents when a statement is not directly mapped.

## Dependencies
Depends on `ExprSequence.h`, Clang `ParentMapContext`, CFG APIs, AST statement classes, language options, and LLVM containers.

## Integration Points
Used by checks that combine CFG blocks with AST evaluation-order reasoning. It compensates for CFG element order not representing all possible subexpression orders.

## Risks
The sequencing model is intentionally simplified and does not fully distinguish value computation from side effects. Multiple AST parents, syntactic/semantic initializer-list forms, and C++ standard-version differences are delicate. The member-call special case intentionally models practical use-after-move behavior rather than a pure standard rule.

## Test/Build Signals
Build signal comes from `clangTidyUtils`. Behavioral tests should come from use-after-move or sequencing-sensitive checks involving calls, init lists, declarations, control-statement init clauses, and member calls.
