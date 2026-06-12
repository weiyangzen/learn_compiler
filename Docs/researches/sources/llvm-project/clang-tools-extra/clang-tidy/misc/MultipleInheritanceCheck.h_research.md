# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/MultipleInheritanceCheck.h

## Purpose
Declares the C++ clang-tidy check that warns on multiple concrete base classes.

## Important APIs/Data Structures
`MultipleInheritanceCheck` derives from `ClangTidyCheck`, gates to C++, overrides matcher registration, `check`, and `onEndOfTranslationUnit`, and owns `InterfaceMap`, a `DenseMap` from `CXXRecordDecl *` to interface classification.

## Control Flow
The implementation uses `isInterface` to memoize base classification during per-record checks, then clears the cache at the end of each translation unit.

## Dependencies
Includes clang-tidy base; the private method uses Clang C++ AST declarations.

## Integration Points
Registered as `misc-multiple-inheritance`. The cache is an implementation performance point visible in the class layout.

## Risks
Cache entries are tied to AST declaration lifetimes and must not persist across translation units.

## Test/Build Signals
Build should validate `CXXBaseSpecifier` and `CXXRecordDecl` availability through transitive declarations. Tests should confirm no stale cache behavior across runs.
