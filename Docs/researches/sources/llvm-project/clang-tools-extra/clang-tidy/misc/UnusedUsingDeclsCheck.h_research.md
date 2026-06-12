# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/UnusedUsingDeclsCheck.h

## Purpose
Declares the C++ check that finds unused using-declarations.

## Important APIs/Data Structures
`UnusedUsingDeclsCheck` derives from `ClangTidyCheck`, gates to C++, overrides matcher registration, `check`, and `onEndOfTranslationUnit`. It owns `Contexts`, a vector of `UsingDeclContext`, and `UsingTargetDeclsCache`, a pointer set of canonical targets.

## Control Flow
The implementation accumulates using declaration contexts during traversal, marks contexts used as referenced declarations appear, and reports unused entries at translation-unit end.

## Dependencies
Includes clang-tidy base APIs, LLVM `SmallPtrSet`, and vector storage.

## Integration Points
Registered as `misc-unused-using-decls`.

## Risks
The scope-insensitive usage model is intentionally conservative and documented in implementation comments.

## Test/Build Signals
Tests should verify state clearing after `onEndOfTranslationUnit` and all supported usage forms.
