# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/UseAnyOfAllOfCheck.h

## Purpose
Declares the C++11 check that suggests replacing certain range-for loops with standard algorithms.

## Important APIs/Data Structures
`UseAnyOfAllOfCheck` derives from `ClangTidyCheck` via inherited constructor, supports C++11, and overrides `registerMatchers` and `check`. It includes `../utils/IncludeInserter.h`.

## Control Flow
The implementation registers loop patterns and emits diagnostics when loops are viable algorithm replacements.

## Dependencies
Depends on `../ClangTidyCheck.h` and include insertion utility declarations.

## Integration Points
Implemented by `UseAnyOfAllOfCheck.cpp` and registered as `readability-use-anyofallof`.

## Risks
Although `IncludeInserter` is included, the listed implementation does not perform include insertion, so future fix-it work would need to wire that in.

## Test/Build Signals
Build validates C++11 gate and hook signatures. Runtime tests should verify diagnostics rather than include insertion.
