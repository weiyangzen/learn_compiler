# Research: sources/llvm-project/clang-tools-extra/clang-tidy/utils/TypeTraits.cpp

## Purpose
`TypeTraits.cpp` implements semantic type-trait helpers used by clang-tidy matchers and checks.

## Important APIs/data structures
- `isExpensiveToCopy()` returns `std::optional<bool>` so dependent or incomplete types can remain unknown.
- `recordIsTriviallyDefaultConstructible()` recursively checks fields and direct bases.
- `isTriviallyDefaultConstructible()` handles arrays, incomplete types, ARC lifetime qualifiers, scalar/vector types, and records.
- `isTriviallyDestructible()` mirrors Clang destructed-type behavior.
- `hasNonTrivialMoveConstructor()` and `hasNonTrivialMoveAssignment()` query C++ record definitions.

## Control flow
Copy expense first rejects dependent/incomplete types, then combines trivial-copy, trivial copy/destroy class, deleted copy constructor, and Objective-C lifetime checks. Default construction recursively reduces arrays and records, rejecting user-provided constructors, polymorphic classes, field initializers, non-trivial fields, and virtual bases.

## Dependencies
The implementation depends on `ASTContext`, `DeclCXX`, `QualType`, record declarations, Clang language options, and LLVM `any_of`/`all_of`.

## Integration points
`Matchers.h` exposes some of these functions as AST matchers. Clang-tidy checks can use the helpers directly when making performance or correctness decisions.

## Risks
Some answers are conservative false for dependent, incomplete, invalid, or ARC-lifetime types. `isExpensiveToCopy()` returns unknown rather than false for unanswerable cases, and callers must preserve that distinction.

## Test/build signals
Tests should cover incomplete/dependent types, trivial and non-trivial records, arrays, deleted copy constructors, Objective-C ARC lifetimes, polymorphic classes, field initializers, virtual bases, and move operations.
