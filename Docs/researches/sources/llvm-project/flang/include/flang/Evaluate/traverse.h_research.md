# Research: sources/llvm-project/flang/include/flang/Evaluate/traverse.h

## Purpose
This header defines a generic traversal framework for `Fortran::evaluate::Expr` trees and surrounding expression-adjacent structures. It gives clients a reusable visitor base that knows how to descend through evaluation nodes, symbols, designators, calls, constants, array constructors, operations, and assignment wrappers.

## Important APIs/Data Structures
`Traverse<Visitor, Result, TraverseAssocEntityDetails>` is the core function object. It dispatches through `std::variant`, `std::optional`, indirections, pointers, vectors, pairs, `Expr<T>`, `Operation<>`, variable/designator nodes, procedure calls, and derived type specs. `AllTraverse`, `AnyTraverse`, and `SetTraverse` provide common combining policies for validation, search, and set collection visitors.

## Control Flow
Client visitors define `Default()`, `Combine(...)`, and selected `operator()` overrides. The base `Traverse` overloads recurse into child nodes and combine results; leaf nodes return the visitor default unless overridden. Symbol traversal optionally follows `AssocEntityDetails::expr()` for associate-like entities before falling back to default behavior.

## Dependencies
The file depends on `expression.h`, `common::Indirection`, semantic symbols and types, and STL containers/type traits. It assumes the full evaluate expression model provides types such as `Constant`, `ProcedureRef`, `ArrayConstructorValue`, `StructureConstructor`, and `Assignment`.

## Integration Points
Semantic and lowering analyses can inherit from the helper templates to scan expressions for invalid constructs, symbol usage, dependencies, or specific subexpressions. The comment points to `CheckSpecificationExpr()` as an example user. The visitor behavior for `semantics::Symbol` is important for any analysis that wants associate entities to expose their defining expressions.

## Risks
Adding new expression node kinds without adding traversal overloads can make analyses silently miss subtrees. `SetTraverse` has platform-dependent merge behavior guarded for older library support. The recursive visitor structure can expose clients to accidental deep recursion or overly broad symbol expansion through associate details.

## Test/Build Signals
Compilation of expression visitors is the main build signal because this is a template header. Behavioral tests should exercise visitors over designators, procedure refs, array constructors, derived constants, and associate entities to catch missing traversal coverage.
