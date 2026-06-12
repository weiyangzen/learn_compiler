# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/UseConcisePreprocessorDirectivesCheck.h

## Purpose
Declares the preprocessor check that suggests concise directive forms for simple `defined` conditions.

## Important APIs/Data Structures
`UseConcisePreprocessorDirectivesCheck` derives from `ClangTidyCheck`, uses inherited construction, overrides `registerPPCallbacks`, and returns true for all language modes.

## Control Flow
The implementation installs `PPCallbacks` and handles directive events during preprocessing rather than AST traversal.

## Dependencies
Depends on `../ClangTidyCheck.h` and preprocessor callback types through the override signature.

## Integration Points
Implemented in `UseConcisePreprocessorDirectivesCheck.cpp` and registered as `readability-use-concise-preprocessor-directives`.

## Risks
Language support is broad, but some replacement forms are only emitted by the implementation in C23/C++23 modes.

## Test/Build Signals
Build validates callback hook signatures. Runtime tests should drive preprocessor events and language-mode gating.
