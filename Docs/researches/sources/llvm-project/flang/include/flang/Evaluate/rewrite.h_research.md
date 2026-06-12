# Research: sources/llvm-project/flang/include/flang/Evaluate/rewrite.h

## Purpose
This header provides a bottom-up expression rewrite framework for Evaluate expression trees. It lets callers define a small rewriter functor and apply it uniformly across nested `Expr<T>` nodes.

## Important APIs/data structures
`is_operation_v` detects operation types through their `operands` member. `Identity` is a no-op rewriter suitable as a base or default.

`Mutator<Rewriter>` traverses and reconstructs expressions, variants, tuples, and operations. It invokes the user rewriter for each reconstructed `Expr<T>` with the active expression member as a second argument, enabling overloads for specific operation alternatives.

Special `MutateOp` overloads preserve extra fields for `Extremum`, `ComplexComponent`, and `LogicalOperation`, whose constructors need metadata beyond operands.

## Control flow
The mutator first rewrites children, constructs a new expression containing the rewritten active member, then visits that new member to call the user rewriter. Non-operation non-expression objects are moved through unchanged.

## Dependencies
The header depends on common visit support, `expression.h`, support Fortran definitions, LLVM STL extras, tuple, type traits, utility, and variant.

## Integration points
Expression folding and transformations can use this framework when they need structural bottom-up traversal independent of semantic folding context. It complements `match.h`, which recognizes shapes but does not rewrite them.

## Risks
Operations with extra constructor state require explicit `MutateOp` support; adding new such operations without updating this header can lose metadata or fail to compile. Move semantics are central, so callers must not use moved-from inputs.

## Test/build signals
Tests should cover identity rewrites, leaf replacements, nested operation rewrites, variant/tuple traversal, preservation of `Extremum::ordering`, `ComplexComponent::isImaginaryPart`, and `LogicalOperation::logicalOperator`, plus lvalue-copy entry behavior.
