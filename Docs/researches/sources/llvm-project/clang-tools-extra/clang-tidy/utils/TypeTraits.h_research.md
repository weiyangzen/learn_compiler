# Research: sources/llvm-project/clang-tools-extra/clang-tidy/utils/TypeTraits.h

## Purpose
`TypeTraits.h` declares semantic type-trait helpers for clang-tidy utilities and checks.

## Important APIs/data structures
- `isExpensiveToCopy()` returns an optional answer for copy-cost classification.
- `isTriviallyDefaultConstructible()` and `recordIsTriviallyDefaultConstructible()` classify default construction.
- `isTriviallyDestructible()` classifies destruction.
- `hasNonTrivialMoveConstructor()` and `hasNonTrivialMoveAssignment()` query move operations.

## Control flow
The header provides declarations; implementation dispatches through Clang AST type and record properties.

## Dependencies
It depends on Clang `ASTContext`, `QualType`, and `RecordDecl`, plus `std::optional`.

## Integration points
`Matchers.h` wraps these functions for AST matcher use, and checks can call them directly.

## Risks
The optional return on copy cost signals that callers must handle unknown types explicitly.

## Test/build signals
Compilation validates type declarations. Unit tests should verify edge cases through the implementation.
