# Research: sources/llvm-project/libc/src/__support/CPP/algorithm.h

## Purpose
Provides a minimal `<algorithm>` equivalent for libc internals.

## Important APIs/Data Structures
Function object tag templates `plus`, `multiplies`, `bit_and`, `bit_or`, `bit_xor`; algorithms `max`, `min`, `abs`, `find_if_not`, `all_of`, and comparator-based `lower_bound`.

## Control Flow
All functions are constexpr inline templates. `lower_bound` uses a count/step binary search over random-access iterators; `all_of` delegates to `find_if_not`.

## Dependencies
Depends on libc attribute/config macros only.

## Integration Points
Used by support code needing basic algorithms without hosted `<algorithm>`.

## Risks
The API is intentionally narrow; iterator category assumptions in `lower_bound` require subtraction and addition. `abs` can overflow for the minimum signed value.

## Test/Build Signals
Declared as CMake header library `algorithm`; compile-time use is the primary signal.
