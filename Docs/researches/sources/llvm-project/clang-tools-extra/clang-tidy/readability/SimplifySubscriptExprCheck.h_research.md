# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/SimplifySubscriptExprCheck.h

## Purpose
Declares the C++ check that simplifies subscript expressions involving unnecessary `data()` calls.

## Important APIs/Data Structures
`SimplifySubscriptExprCheck` derives from `ClangTidyCheck`, supports C++, overrides matcher registration, checking, option storage, and requests `TK_IgnoreUnlessSpelledInSource`. It stores configured `Types`.

## Control Flow
The constructor parses type configuration; implementation registers the `data()[...]` matcher and emits fix-its.

## Dependencies
Depends on `../ClangTidyCheck.h`.

## Integration Points
Implemented by `SimplifySubscriptExprCheck.cpp` and registered as `readability-simplify-subscript-expr`.

## Risks
The type list uses `StringRef` and relies on option string lifetime.

## Test/Build Signals
Build should check option serialization. Runtime tests should verify default and configured type matching.
