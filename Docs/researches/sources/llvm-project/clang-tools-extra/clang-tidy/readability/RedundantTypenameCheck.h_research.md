# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/RedundantTypenameCheck.h

## Purpose
Declares the C++ check that finds redundant `typename` keywords.

## Important APIs/Data Structures
`RedundantTypenameCheck` derives from `ClangTidyCheck`, supports C++, overrides matcher registration and checking, and requests `TK_IgnoreUnlessSpelledInSource`.

## Control Flow
The `.cpp` registers type-location matchers and removes redundant elaborated keyword tokens.

## Dependencies
Depends on `../ClangTidyCheck.h`.

## Integration Points
Implemented by `RedundantTypenameCheck.cpp` and registered as `readability-redundant-typename`.

## Risks
Correctness depends on language-version-specific matcher logic in the implementation.

## Test/Build Signals
Build should validate traversal kind and language support; runtime tests should cover C++20 implicit typename contexts.
