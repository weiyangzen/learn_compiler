# Research: sources/llvm-project/clang-tools-extra/clang-tidy/llvm/UseRangesCheck.h

## Purpose
Declares the LLVM range-algorithm specialization.

## Important APIs/Data Structures
`UseRangesCheck` derives from `utils::UseRangesCheck` and overrides `getReplacerMap`, `createDiag`, and `getFreeBeginEndMethods`.

## Control Flow
The header defines the hooks the base utility calls to discover replacement functions, diagnostic text, and supported begin/end pairs.

## Dependencies
Depends on the shared `../utils/UseRangesCheck.h` abstraction.

## Integration Points
Registered by the LLVM module as `llvm-use-ranges` and documented as replacing STL iterator algorithms with LLVM range algorithms.

## Risks
The class is configuration-only; errors in replacement policy are expressed through override implementations, not through state in the header.

## Test/Build Signals
Build signal is successful linkage with the shared UseRanges utility. Tests should verify the LLVM-specific overrides are used.
