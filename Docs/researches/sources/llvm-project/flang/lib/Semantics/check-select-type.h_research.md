# Research: sources/llvm-project/flang/lib/Semantics/check-select-type.h

## Purpose
This header declares the semantic checker for `SELECT TYPE` constructs. It exposes the visitor entry point and hides detailed type-case analysis in the implementation file.

## Important APIs/data structures
`SelectTypeChecker` virtually derives from `BaseChecker`, stores `SemanticsContext &`, and exposes `void Enter(const parser::SelectTypeConstruct &)`. It also declares a private `GetExprFromSelector(const parser::Selector &)` helper returning `const SomeExpr *`.

## Control flow
The header has no runtime control flow. It establishes that this checker runs on `Enter`, which lets the implementation inspect the construct and its type guards as a unit.

## Dependencies
The direct include is `flang/Semantics/semantics.h`. Parser types `SelectTypeConstruct` and `Selector` are forward declared, reducing parse-tree coupling in the header.

## Integration points
The class is consumed by the semantic traversal framework as a `BaseChecker`. Its private helper interface ties the checker to expression-analysis results attached to selector parse-tree nodes.

## Risks
The checker stores a raw reference to `SemanticsContext`, so lifetime is owned externally. Any parser rename or traversal hook change must be reflected here and in the `.cpp` implementation.

## Test/build signals
Header-level build coverage comes from compiling the semantic checker registration and implementation. Runtime behavior should be validated by tests that compile Fortran `SELECT TYPE` examples and assert emitted semantic diagnostics.
