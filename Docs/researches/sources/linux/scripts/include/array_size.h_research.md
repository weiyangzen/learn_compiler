# Research: sources/linux/scripts/include/array_size.h

## Purpose
This small host-tool header provides the `ARRAY_SIZE()` macro for script-side C utilities that need kernel-style array element counts without including the full kernel headers.

## Important APIs/Data Structures
`ARRAY_SIZE(arr)` expands to `sizeof(arr) / sizeof((arr)[0])`. It is guarded by `ARRAY_SIZE_H`.

## Control Flow
There is no runtime control flow. The macro is evaluated at compile time wherever it is used.

## Dependencies
It has no include dependencies and relies only on standard C `sizeof` behavior.

## Integration Points
`hashtable.h` uses it to compute table sizes. Other host tools can include it when they need a lightweight array count helper.

## Risks
Like the classic simple macro, it does not reject pointers, so callers must pass real arrays. It intentionally omits stronger kernel compile-time type checks.

## Test/Build Signals
Signals are host tools compiling with `ARRAY_SIZE()` and correct static sizing for arrays such as hash bucket arrays.
