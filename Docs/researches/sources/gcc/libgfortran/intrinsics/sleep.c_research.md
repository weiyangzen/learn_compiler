# Research: sources/gcc/libgfortran/intrinsics/sleep.c

## Purpose
Implements the `SLEEP` intrinsic by deferring to the host sleep facility when available.

## Important APIs and Data Structures
- `sleep_i4_sub`, `sleep_i8_sub`: subroutine entry points for 4-byte and 8-byte integer arguments.
- On MinGW, `Sleep` is adapted to the Unix-like `sleep(x)` interface through macros.

## Control Flow
When `HAVE_SLEEP` is defined, the entry points clamp negative inputs to zero and pass the result to `sleep`. On MinGW the file remaps to `Sleep(1000 * x)` and defines `HAVE_SLEEP` locally.

## Dependencies
- `libgfortran.h` for integer types and export macros.
- `<unistd.h>` when present.
- Windows `<windows.h>` on MinGW.

## Integration Points
This is a pure runtime wrapper with no descriptor interaction. Frontend lowering only needs to pick the appropriate integer-kind symbol.

## Risks
- 8-byte values are truncated to `unsigned int` before sleeping.
- Negative input policy is a compatibility choice copied from g77 rather than a standard-mandated behavior.
- If `HAVE_SLEEP` is absent, no symbols are emitted from this file, so platform configuration must stay consistent with callers.

## Test/Build Signals
Compile-time behavior is entirely feature-driven. Useful checks include negative values, MinGW builds, and confirming that platforms without sleep support do not accidentally reference these entry points.
