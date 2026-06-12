# Research: sources/linux/include/linux/stddef.h

## Purpose
This header provides kernel-local standard definitions, offset helpers, flexible-array helpers, and struct grouping macros.

## Important APIs/Data Structures
Important macros include `NULL`, `offsetof()`, `sizeof_field()`, `offsetofend()`, `struct_group()`, `struct_group_attr()`, `struct_group_tagged()`, `DECLARE_FLEX_ARRAY()`, and `TRAILING_OVERLAP()`. It also defines enum values for false/true if not already handled by surrounding headers.

## Control Flow
There is no runtime control flow. The macros shape struct layout and compile-time offset/size calculations.

## Dependencies
It depends on compiler builtins such as `__builtin_offsetof` and on compiler support for anonymous structs/unions and flexible arrays as used by kernel macros.

## Integration Points
The header is used throughout the kernel for container layout, hardened copies over grouped fields, flexible array members, and trailing-overlap declarations.

## Risks
Risks include unexpected layout changes from grouping macros, misuse of flexible arrays in non-final positions, relying on `NULL` type in non-pointer contexts, and incorrect assumptions about trailing overlap bounds.

## Test/Build Signals
Signals include compile-time layout checks, `FORTIFY_SOURCE` and bounds-checking builds, struct layout selftests, and compiler matrix builds for anonymous union/flexible-array support.
