# Research: sources/llvm-project/flang/include/flang/Semantics/type.h

## Purpose
Defines Flang's semantic type model for intrinsic types, character lengths, array bounds/shapes, derived type specifications, and declaration type specifications.

## Important APIs/Data Structures
Core types include `Bound`, `ParamValue`, `IntrinsicTypeSpec`, `NumericTypeSpec`, `LogicalTypeSpec`, `CharacterTypeSpec`, `ShapeSpec`, `ArraySpec`, `DerivedTypeSpec`, and `DeclTypeSpec`. Aliases connect semantic code to evaluate expressions: `SomeExpr`, `MaybeExpr`, `KindExpr`, and subscript expressions. APIs support parameter cooking/evaluation, PDT instantiation, type equivalence, polymorphism checks, array-shape classification, and Fortran rendering.

## Control Flow
Array shape predicates are inline checks over `ShapeSpec` bounds. `DerivedTypeSpec` starts with raw parser parameters, cooks them against the type definition, evaluates them in a folding context, and may instantiate a specialized scope. `DeclTypeSpec` wraps intrinsic, derived, assumed, and unlimited-polymorphic categories in a variant.

## Dependencies
Depends on common idioms, evaluate expressions, parser char blocks, Fortran support enums, and variant/optional containers.

## Integration Points
`Symbol` detail classes store pointers to `DeclTypeSpec`; `Scope` creates and interns type specs; semantic tools inspect shape/type properties; lowering consumes final symbol/type metadata.

## Risks
The comments note shape categories are not always distinguishable without symbol attributes. PDT instantiation must maintain correct scope ownership and parameter evaluation. Equality and interface-equivalence behavior can affect overload resolution.

## Test/Build Signals
Tests should cover intrinsic kind defaults, character length parameters, assumed/deferred/implied/assumed-rank arrays, PDT parameters, class/type polymorphism, unlimited polymorphic entities, and derived-type instantiation.
