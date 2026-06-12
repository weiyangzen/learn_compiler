# Research: sources/gcc/libgfortran/intrinsics/time.c

## Purpose
Implements the legacy g77 `TIME` and `TIME8` intrinsics as thin wrappers around `time(NULL)`.

## Important APIs and Data Structures
- `time_func(void)`: returns current epoch seconds as `GFC_INTEGER_4`.
- `time8_func(void)`: returns current epoch seconds as `GFC_INTEGER_8`.

## Control Flow
Each function simply calls `time(NULL)` and casts the result to the requested Fortran integer kind.

## Dependencies
- `libgfortran.h` for types and export macros.
- `<time.h>` for `time`.

## Integration Points
These are compatibility intrinsics rather than the richer `DATE_AND_TIME` or `SYSTEM_CLOCK` interfaces. Frontend lowering selects one of the two symbols depending on requested integer kind.

## Risks
- `time_func` can truncate on platforms where `time_t` exceeds 32 bits.
- There is no explicit error handling for `time()` returning `(time_t)-1`.

## Test/Build Signals
This file is trivial; testing mainly confirms ABI presence and that kind-4 and kind-8 forms track the same epoch value modulo narrowing.
