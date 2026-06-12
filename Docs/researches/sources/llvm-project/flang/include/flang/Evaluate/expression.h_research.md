# Research: sources/llvm-project/flang/include/flang/Evaluate/expression.h

## Purpose
This header defines Flang's type-safe expression tree model. Expressions are owned trees, not DAGs, and are represented by `Expr<T>` specializations whose variants encode the valid constants, designators, calls, operations, array constructors, and typeless forms for each result type.

## Important APIs/data structures
`ExpressionBase<RESULT>` provides common type, rank, corank, formatting, dump, and rewrite hooks. `Operation<DERIVED, RESULT, OPERANDS...>` is the CRTP base for unary/binary operations and owns operand expressions through `CopyableIndirection`.

Operations include `Convert`, `Parentheses`, `Negate`, `ComplexComponent`, `Not`, `SetLength`, arithmetic operators, `RealToIntPower`, `Extremum`, `ComplexConstructor`, `Concat`, `LogicalOperation`, `Relational`, and `ConditionalExpr`.

Array construction uses `ArrayConstructorValue`, `ImpliedDo`, `ArrayConstructorValues`, and specialized `ArrayConstructor` classes for character and derived types. Derived scalar expressions use `StructureConstructor`. Generic expression forms include `Expr<SomeKind<CAT>>`, `Expr<SomeCharacter>`, `Expr<SomeDerived>`, and `Expr<SomeType>`.

`Assignment`, `GenericExprWrapper`, and `GenericAssignmentWrapper` support analyzed parse tree attachment.

## Control flow
Expression consumers generally visit the active `u` variant. Operation rank follows operands, with binary operations taking the non-scalar compatible operand shape. Conditional expressions use branch types and ranks. Generic wrapping lifts specific expressions into category-wide and fully generic variants.

## Dependencies
The header depends on `common.h`, `constant.h`, `formatting.h`, `type.h`, `variable.h`, parser character blocks, and common template/indirection utilities.

## Integration points
This is the central AST contract for folding, shape analysis, matching, rewriting, intrinsic calls, assignment analysis, and formatting. Many other listed headers inspect or construct these expression nodes.

## Risks
Variant alternatives must stay aligned with Fortran semantic validity; adding a new operation requires updating folding, formatting, matching, rewriting, and operation-code utilities. Generic `Expr<SomeType>` also carries typeless BOZ/null/procedure forms, so code assuming typed category expressions must check first.

## Test/build signals
Extern template declarations and `INSTANTIATE_EXPRESSION_TEMPLATES` are key build signals. Tests should cover construction, equality, rank propagation, generic wrapping, conditional derived polymorphism, array constructor implied DOs, relation packaging, and parse-tree wrapper lifetimes.
