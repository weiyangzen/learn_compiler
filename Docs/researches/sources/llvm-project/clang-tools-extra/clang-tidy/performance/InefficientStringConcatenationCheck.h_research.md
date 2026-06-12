# Research: sources/llvm-project/clang-tools-extra/clang-tidy/performance/InefficientStringConcatenationCheck.h

## Purpose
Declares the inefficient string concatenation performance check.

## Important APIs/Data Structures
The class stores immutable `StrictMode` and overrides language support, matcher registration, diagnostics, and option storage.

## Control Flow
The header defines the clang-tidy interface while the `.cpp` controls loop-only versus strict matching.

## Dependencies
Depends on `ClangTidyCheck`.

## Integration Points
Integrated in the performance module as a C++ check.

## Risks
Option state is fixed at construction, so tests must configure before running matchers.

## Test/Build Signals
Build/test signals include option round-tripping and C++ language gating.
