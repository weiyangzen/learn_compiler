# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/ReplaceRandomShuffleCheck.h

## Purpose
Declares the random-shuffle replacement check.

## Important APIs/Data Structures
`ReplaceRandomShuffleCheck` derives from `ClangTidyCheck`, stores a `utils::IncludeInserter`, and overrides preprocessor callback registration, option storage, matcher registration, and `check`.

## Control Flow
The class is enabled for C++11 and later. Construction sets up include insertion state; runtime matching and fix generation happen in the implementation.

## Dependencies
Includes `../ClangTidyCheck.h` and `../utils/IncludeInserter.h`.

## Integration Points
Registered under `modernize-replace-random-shuffle`. The header documents the standard-library motivation: `std::random_shuffle` removal in C++17.

## Risks
The header promises replacement with `std::shuffle`, but semantic equivalence depends on the implementation’s selected generator and original overload.

## Test/Build Signals
Build validates include-inserter declarations and callback overrides. Tests should verify the documented transformation across language modes supported by the check.
