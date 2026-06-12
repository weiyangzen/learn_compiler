# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/PredictableRandCheck.h

## Purpose
Declares the clang-tidy check warning on predictable `rand()` usage.

## Important APIs/Data Structures
`PredictableRandCheck` derives from `ClangTidyCheck`, has an inline constructor, and overrides matcher registration and `check`.

## Control Flow
The implementation matches calls and reports immediately.

## Dependencies
Includes clang-tidy base APIs.

## Integration Points
Registered in the misc module as `misc-predictable-rand`.

## Risks
No options are exposed for alternative random APIs or suppression lists.

## Test/Build Signals
Build should validate the basic clang-tidy override contract.
