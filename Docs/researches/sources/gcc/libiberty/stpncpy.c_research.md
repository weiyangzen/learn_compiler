# Research: sources/gcc/libiberty/stpncpy.c

## Purpose
Provides a compatibility implementation of `stpncpy`, the fixed-width copy routine that returns the end position of the copied non-padding bytes.

## Important APIs/Data Structures
Public API: `char *stpncpy (char *dst, const char *src, size_t len)`. It uses `strlen` to compute the non-padding boundary and `strncpy` to perform the actual copy/pad operation.

## Control Flow
The function measures the source length, clamps that logical length to `len`, calls `strncpy(dst, src, len)` so the destination is padded as required, and returns `dst + n`, where `n` is the number of non-padding bytes copied.

## Dependencies
Includes `ansidecl.h` and `stddef.h`, then references external `strlen` and `strncpy`.

## Integration Points
This shim lets callers use GNU/POSIX cursor-style fixed-field copies even when the host libc lacks the symbol.

## Risks
Like `strncpy`, the function does not guarantee a NUL terminator when `src` is at least `len` bytes long. It also inherits the cost and semantics of padding the full `len`.

## Test/Build Signals
No test harness is embedded in the file. The only build signal is the documented fallback role.
