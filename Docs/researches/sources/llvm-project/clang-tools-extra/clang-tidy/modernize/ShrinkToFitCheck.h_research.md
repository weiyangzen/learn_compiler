# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/ShrinkToFitCheck.h

## Purpose
Declares the shrink-to-fit modernization check.

## Important APIs/Data Structures
`ShrinkToFitCheck` derives from `ClangTidyCheck`, has an inline constructor, gates on C++11, and overrides matcher registration, checking, and traversal kind.

## Control Flow
The class participates in the normal clang-tidy lifecycle and requests source-spelled traversal.

## Dependencies
Includes `../ClangTidyCheck.h`.

## Integration Points
Registered as `modernize-shrink-to-fit`. The header comment defines the copy-and-swap idiom targeted by the implementation.

## Risks
The check’s usefulness depends on correct recognition of shrinkable container types and avoiding unrelated `swap` patterns.

## Test/Build Signals
Build verifies callback signatures. Tests should assert the C++11 gate and the documented replacement with `shrink_to_fit()`.
