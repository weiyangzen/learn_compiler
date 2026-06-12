# Research: sources/llvm-project/flang/include/flang/Evaluate/shape.h

## Purpose
This header declares shape analysis for expressions and designators. Shapes are represented as vectors of optional scalar integer extent expressions, allowing unknown extents while preserving rank.

## Important APIs/data structures
`ExtentType`, `ExtentExpr`, `MaybeExtentExpr`, and `Shape` define the shape representation. APIs convert between `Shape`, extent arrays, constant shapes, and `ConstantSubscripts`; compute rank, size, bounds, extents, cobounds, trip counts, and conformance.

`GetShapeHelper` traverses expressions to infer shapes. It handles constants, symbols, components, array refs, coarray refs, substrings, procedure refs, array constructors, conditional expressions, and binary operations.

`CheckConformanceFlags` controls scalar expansion and deferred-shape treatment for compile-time conformance diagnostics.

## Control flow
`GetShape` invokes `GetShapeHelper` and optionally folds the result with a `FoldingContext`. Array constructor extents are summed from element extents, with implied-DO trip counts when bounds do not depend on implied-DO indices. Conditional expressions return a common static shape only when branches match; otherwise they preserve rank with unknown extents.

## Dependencies
The header depends on `expression.h`, `traverse.h`, `variable.h`, common indirection, `type.h`, optional, and variant. It forward-declares parser messages and `FoldingContext`.

## Integration points
Folding, semantic checks, intrinsic validation, array constructor handling, bounds inquiries, and constant initializer logic all depend on this shape contract.

## Risks
Unknown extents are represented as nullopt, so callers must not treat known rank as known size. `invariantOnly` changes whether returned expressions may reference scope-local symbols. Empty dimension upper bounds require folded compile-time extents for safe `UBOUND` behavior.

## Test/build signals
Tests should cover scalar, explicit-shape, implied-shape, deferred-shape, array constructor, implied-DO, conditional expression, coarray bounds, trip-count, conformance flags, negative extents, and context-free shape queries.
