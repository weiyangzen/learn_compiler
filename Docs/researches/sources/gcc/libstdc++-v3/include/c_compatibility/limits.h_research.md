# Research: sources/gcc/libstdc++-v3/include/c_compatibility/limits.h

## Purpose
This compatibility header keeps the C header spelling `<limits.h>` available in C++.

## Important APIs/Data Structures
It exports no local declarations; the payload is the limit macros from `<climits>`.

## Control Flow
The file is a minimal include guard around `#include <climits>`.

## Dependencies
Its only dependency is `<climits>`.

## Integration Points
Any C++ source using `<limits.h>` goes through this forwarding wrapper.

## Risks
Behavior is fully inherited from `<climits>` and compiler/platform numeric-limit definitions.

## Test/Build Signals
Compile tests should verify that the expected integer limit macros are visible after inclusion.
