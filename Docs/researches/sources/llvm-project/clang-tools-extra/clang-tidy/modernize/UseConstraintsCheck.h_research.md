# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseConstraintsCheck.h

## Purpose
Declares the C++20 constraints modernization check.

## Important APIs/Data Structures
`UseConstraintsCheck` derives from `ClangTidyCheck`, has an inline constructor, and overrides matcher registration, checking, and language support.

## Control Flow
The class is active only when `LangOpts.CPlusPlus20` is true. Matching and fix generation are fully implemented in the source file.

## Dependencies
Includes `../ClangTidyCheck.h`.

## Integration Points
Registered as `modernize-use-constraints`. The header comment states the high-level contract: replace `enable_if` with `requires` clauses.

## Risks
No options are exposed, so unsupported edge cases must be skipped rather than made configurable.

## Test/Build Signals
Build confirms the C++20 gate and callback signatures. Tests should assert that pre-C++20 runs do not enable the check.
