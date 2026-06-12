# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseBoolLiteralsCheck.h

## Purpose
Declares the bool-literal modernization check.

## Important APIs/Data Structures
`UseBoolLiteralsCheck` derives from `ClangTidyCheck` and stores `IgnoreMacros`.

## Control Flow
The check is active in C++ mode, stores options, registers AST matchers, and handles matches.

## Dependencies
Includes `../ClangTidyCheck.h`.

## Integration Points
Registered as `modernize-use-bool-literals`. The header comment describes integer literals cast to bool as the target pattern.

## Risks
The header exposes only macro configurability; all semantic selectivity must be in the matcher implementation.

## Test/Build Signals
Build validates overrides and option storage. Tests should verify `IgnoreMacros` default behavior.
