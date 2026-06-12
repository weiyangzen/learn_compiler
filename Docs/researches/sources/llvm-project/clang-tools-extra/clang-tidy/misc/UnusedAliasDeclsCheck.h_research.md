# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/UnusedAliasDeclsCheck.h

## Purpose
Declares the C++11 check for unused namespace alias declarations.

## Important APIs/Data Structures
`UnusedAliasDeclsCheck` derives from `ClangTidyCheck`, gates to C++11, overrides matcher registration, `check`, and `onEndOfTranslationUnit`, and owns `FoundDecls`.

## Control Flow
The implementation accumulates alias declarations and observed uses during traversal, then reports unused aliases at translation-unit end.

## Dependencies
Includes clang-tidy base APIs and LLVM `DenseMap`.

## Integration Points
Registered as `misc-unused-alias-decls`.

## Risks
The map stores `CharSourceRange` validity as usage state, which is compact but easy to misread.

## Test/Build Signals
Tests should validate end-of-TU diagnostics and fix-it ranges.
