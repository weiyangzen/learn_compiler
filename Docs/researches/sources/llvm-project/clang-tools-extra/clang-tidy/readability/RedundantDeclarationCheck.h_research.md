# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/RedundantDeclarationCheck.h

## Purpose
Declares `RedundantDeclarationCheck`, a clang-tidy check for redundant variable and function declarations.

## Important APIs/Data Structures
The class derives from `ClangTidyCheck`, has a constructor, `storeOptions`, `registerMatchers`, and `check`. Its sole private option is `IgnoreMacros`.

## Control Flow
The implementation uses matcher callbacks to find later declarations and compares them to previous declarations. The header establishes option persistence support.

## Dependencies
Includes `../ClangTidyCheck.h`.

## Integration Points
Registered as `readability-redundant-declaration` by the readability module.

## Risks
The check works across declarations that may reside in different files, so option defaults and diagnostic policy should be documented and stable.

## Test/Build Signals
Build validates the declaration. Tests should verify option storage and macro filtering.
