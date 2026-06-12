# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/RedundantInlineSpecifierCheck.h

## Purpose
Declares the check that reports redundant `inline` specifiers.

## Important APIs/Data Structures
The class derives from `ClangTidyCheck`, overrides matcher registration and checking, uses `TK_IgnoreUnlessSpelledInSource`, and stores `StrictMode`. It declares a templated private helper `handleMatchedDecl`.

## Control Flow
The constructor initializes `StrictMode`. The implementation registers relevant declarations and uses the helper to emit diagnostics.

## Dependencies
Depends on `../ClangTidyCheck.h`, matcher result types, source manager, and `StringRef` via framework declarations.

## Integration Points
Implemented by `RedundantInlineSpecifierCheck.cpp` and registered in `ReadabilityTidyModule.cpp`.

## Risks
The templated helper must remain defined in the `.cpp` for only the instantiated declaration types used there. Traversal kind is important for source-token removal.

## Test/Build Signals
Build verifies the template declaration and options access. Behavioral tests should exercise `StrictMode`.
