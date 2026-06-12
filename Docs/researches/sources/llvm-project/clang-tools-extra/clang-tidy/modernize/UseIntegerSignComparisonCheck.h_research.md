# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseIntegerSignComparisonCheck.h

## Purpose
Declares the integer sign comparison modernization check.

## Important APIs/Data Structures
Stores `utils::IncludeInserter` and `EnableQtSupport`. Overrides option storage, preprocessor callback registration, matcher registration, checking, and language support.

## Control Flow
The language gate depends on both standard mode and `EnableQtSupport`, allowing C++20 standard comparison utilities or Qt’s C++17 backport.

## Dependencies
Includes `../ClangTidyCheck.h`, `../utils/IncludeInserter.h`, and AST match finder declarations.

## Integration Points
Registered as `modernize-use-integer-sign-comparison`. Include insertion is prepared through preprocessor callbacks.

## Risks
The language support method reads an option-backed member, so construction order and option parsing matter.

## Test/Build Signals
Build validates include insertion and callback signatures. Tests should verify the C++20/C++17+Qt language matrix.
