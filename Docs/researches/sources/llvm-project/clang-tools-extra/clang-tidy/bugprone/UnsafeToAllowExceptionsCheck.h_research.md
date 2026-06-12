# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/UnsafeToAllowExceptionsCheck.h

## Purpose
Declares the C++ exceptions check for functions that should not be potentially throwing.

## Important APIs/data structures
Stores `CheckedSwapFunctions`, gates on C++ with exceptions, and overrides option storage, matcher registration, and diagnostics.

## Control flow
Construction loads a semicolon-separated swap-like function list that the implementation uses during matcher construction.

## Dependencies
Depends on clang-tidy base APIs and language options.

## Integration points
Included by its implementation; no module registration appears in the listed subset.

## Risks
The option is stored as a vector of `StringRef`, so lifetime remains tied to option storage and must not be rebuilt from temporary strings incorrectly.

## Test/build signals
Build validates matcher callback declarations; tests should verify language gating and option round-trip.
