# Research: sources/linux/tools/lib/vsprintf.c

## Purpose
Implements kernel-style bounded formatting helpers for tools code: `vscnprintf()`, `scnprintf()`, and `scnprintf_pad()`.

## Important APIs/Data Structures
`vscnprintf()` wraps `vsnprintf()` and returns the number of characters actually available in the buffer, capped at `size - 1`. `scnprintf()` is the variadic wrapper. `scnprintf_pad()` formats and pads the remaining buffer with spaces.

## Control Flow
Each function delegates to `vsnprintf()` or `vscnprintf()`, compares the result with `size` cast to `ssize_t`, and returns a capped count. `scnprintf_pad()` writes spaces from the formatted length to `size`, then writes a NUL terminator.

## Dependencies
Includes `sys/types.h`, `linux/kernel.h`, and `stdio.h` for `va_list`/formatting support from included headers.

## Integration Points
Used by tools code that expects kernel formatting semantics instead of raw libc `snprintf()` return semantics.

## Risks
When `size` is zero, the cap expression yields `-1`, which matches some kernel helper assumptions but can surprise callers. `scnprintf_pad()` writes `buf[size] = 0` after filling to `i == size`, so callers must provide a buffer with room for the terminator.

## Test/Build Signals
Tests should cover truncation, exact fits, zero-size buffers, padding behavior, and variadic formatting. Build signal is successful inclusion through `linux/kernel.h`.
