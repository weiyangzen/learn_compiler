# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/RedundantLambdaParameterListCheck.h

## Purpose
Declares the C++11 readability check for redundant empty lambda parameter lists.

## Important APIs/Data Structures
`RedundantLambdaParameterListCheck` derives from `ClangTidyCheck`, supports C++11 or later, requests `TK_IgnoreUnlessSpelledInSource`, and overrides `registerMatchers` and `check`.

## Control Flow
The framework applies the C++11 language gate, then the implementation matches and rewrites lambda expressions.

## Dependencies
Depends on `../ClangTidyCheck.h`.

## Integration Points
Implemented by `RedundantLambdaParameterListCheck.cpp` and registered by the readability module.

## Risks
Language-version gating is broad; finer grammar distinctions are handled in the implementation.

## Test/Build Signals
Build validates hook signatures. Runtime tests should check language-mode-sensitive fix-it availability.
