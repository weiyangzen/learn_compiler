# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/UppercaseLiteralSuffixCheck.h

## Purpose
Declares the check that enforces uppercase or configured literal suffix spelling.

## Important APIs/Data Structures
`UppercaseLiteralSuffixCheck` derives from `ClangTidyCheck`, overrides matcher registration, checking, option storage, and requests `TK_IgnoreUnlessSpelledInSource`. It stores `NewSuffixes` and `IgnoreMacros`.

## Control Flow
The constructor reads suffix configuration and macro behavior; implementation matches literals and emits diagnostics/fix-its.

## Dependencies
Depends on `../ClangTidyCheck.h`.

## Integration Points
Implemented by `UppercaseLiteralSuffixCheck.cpp` and registered as `readability-uppercase-literal-suffix`.

## Risks
Configured suffix list uses `StringRef` values and must remain valid for the check lifetime.

## Test/Build Signals
Build validates option storage. Runtime tests should cover default uppercase and configured suffix behavior.
