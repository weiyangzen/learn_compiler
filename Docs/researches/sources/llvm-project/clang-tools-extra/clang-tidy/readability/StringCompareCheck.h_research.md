# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/StringCompareCheck.h

## Purpose
Declares the C++ readability check that discourages `compare()` for string equality or inequality testing.

## Important APIs/Data Structures
`StringCompareCheck` derives from `ClangTidyCheck`, supports C++, overrides matcher registration, checking, option storage, and stores `StringLikeClasses`.

## Control Flow
The constructor reads configured class names; `.cpp` handles matcher registration and fix-it generation.

## Dependencies
Depends on `../ClangTidyCheck.h` and `<vector>`.

## Integration Points
Implemented in `StringCompareCheck.cpp` and registered as `readability-string-compare`.

## Risks
Configuration is immutable after construction and uses `StringRef` entries.

## Test/Build Signals
Build verifies option hooks; behavioral tests should cover configured string-like class lists.
