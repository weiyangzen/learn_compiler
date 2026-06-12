# Research: sources/llvm-project/flang/include/flang/Evaluate/match.h

## Purpose
This header defines composable pattern matching utilities for Evaluate expression trees. It lets callers match typed expressions and specific operation shapes without writing repeated variant traversal code.

## Important APIs/data structures
`is_operation_v` detects operation-like types by the presence of `operands`. `deparen` strips parentheses for specific intrinsic expressions while intentionally deleting generic `Expr<SomeType>` deparenthesizing to avoid ambiguous return types.

Patterns include `TypePattern<T>`, `AnyOfPattern<Patterns...>`, `ExprPattern<T>`, `OperationPattern<OpType, Ops...>`, and `LogicalOperationPattern<Operator, ValType, Ops...>`. Namespace aliases and builders include `Expr`, `Op`, `LogicalOp`, `logical`, `match`, `add`, and `mul`.

## Control flow
Pattern matching is recursive. An operation pattern visits a deparenthesized expression variant, checks operation type and operand count, then matches each operand pattern. `AnyOfPattern` tries alternatives in order and stores a pointer to the matched pattern. Logical operation patterns first check the logical operator opcode, then delegate to operation matching.

## Dependencies
The header includes common Fortran constants, common visit support, `expression.h`, support Fortran definitions, LLVM STL extras, tuple, type traits, utility, and variant.

## Integration points
Optimization, rewrite, or folding code can use these matchers to identify expression forms such as `Add(x,y)` or `Multiply(x,y)` while retaining typed references to matched inputs.

## Risks
The matcher is compile-time type-driven; generic expressions and typeless expressions need explicit handling. `AnyOfPattern` requires all alternatives to be constructible from the same operands. Stored `ref` pointers are only valid while the input and pattern objects remain alive.

## Test/build signals
Tests should cover leaf type capture, parenthesized matches, mismatched operand counts, logical opcode filtering, `AnyOfPattern` selection, generic-expression compile errors for deleted `deparen`, and additive/multiplicative builder helpers.
