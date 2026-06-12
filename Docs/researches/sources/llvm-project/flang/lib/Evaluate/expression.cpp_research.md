# Research: sources/llvm-project/flang/lib/Evaluate/expression.cpp

## Purpose

`expression.cpp` implements common behavior for Flang expression tree nodes: type, rank, corank, character length, equality, array constructor metadata, structure constructor lookup, generic wrapper deletion, and kind queries.

## Important APIs and Data Structures

- `Expr<T>` and `ExpressionBase<A>` provide variant-based expression access.
- `Expr<Character>::LEN()` and `Expr<SomeCharacter>::LEN()` compute character lengths when derivable.
- `ExpressionBase::GetType()`, `Rank()`, and `Corank()` dispatch to contained expression alternatives.
- Equality operators cover operations, conditionals, constructors, relational expressions, implied-do constructs, and typed expressions.
- `StructureConstructor` stores a derived type spec and component expressions.
- `GenericExprWrapper` and `GenericAssignmentWrapper` own erased expression and assignment storage.

## Control Flow

Character length dispatch handles constants, array constructors, parentheses, conversions, concatenation, extrema, conditional expressions, designators, function references, and explicit `SetLength` nodes. Generic type and rank queries visit the expression variant and ignore typeless alternatives. Equality delegates to each node's stored operator and operands. `StructureConstructor::Find()` first checks direct components, then creates or searches parent components for extended derived types. Kind queries visit `SomeKind` and `SomeCharacter` alternatives.

## Dependencies

The file depends on Evaluate expression, common, tools, variable, integer power, parser character blocks and messages, semantic scopes, symbols, type tools, and LLVM raw streams. It relies on semantic helpers for parent component and derived-type information.

## Integration Points

Type, rank, corank, length, equality, and structure-constructor lookup are used throughout folding, checking, characteristics, formatting, and lowering preparation. Parent component reconstruction lets constant derived-type values expose inherited components. Generic wrappers support parser and semantic storage of erased expressions and assignments.

## Risks

Character length inference is conservative; missed cases can prevent folding or shape validation but over-aggressive inference can accept invalid length expressions. Structure constructor parent lookup assumes parent components are first and constant-derived parent values can be reconstructed. Variant equality must stay aligned with expression node additions or transformations may miscompare expressions.

## Test and Build Signals

Tests should include character length expressions for concatenation, `REPEAT`, conditionals, conversions, designators, and function refs; equality checks for expression tree forms; derived structure constructors with inherited components; and kind queries over `SomeKind` variants. Build signals include successful `INSTANTIATE_EXPRESSION_TEMPLATES` expansion.
