# Research: sources/linux/tools/include/uapi/linux/stddef.h

## Purpose
This header provides small UAPI-safe helper macros for inline annotations, mirrored struct groups, flexible arrays inside unions, and optional counted-by annotations.

## Important APIs/Data Structures
`__always_inline` maps to `__inline__` if not already defined. `__struct_group()` creates an anonymous and named struct view with the same members, supporting layout reasoning without losing direct member access. `__DECLARE_FLEX_ARRAY()` makes flexible arrays usable in union contexts, with a C++ fallback to zero-length arrays. `__counted_by` is conditionally defined as empty when compiler support is unavailable.

## Control Flow
There is no runtime control flow. These macros affect C/C++ declaration expansion at compile time.

## Dependencies
The file is self-contained and avoids pulling in heavier headers.

## Integration Points
It is included by UAPI headers that need layout-preserving member groups or flexible array declarations compatible with both C and C++ consumers.

## Risks
Macro expansion affects ABI layout. Incorrect use of `__struct_group()` can accidentally change alignment or duplicate member names. C and C++ behavior differs for empty structs, so compatibility branches must remain intact.

## Test/Build Signals
Build signals include compiling representative C and C++ users that instantiate structs using these macros and checking `sizeof`, offsets, and flexible-array placement.
