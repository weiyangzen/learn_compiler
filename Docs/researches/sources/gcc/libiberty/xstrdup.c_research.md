# Research: sources/gcc/libiberty/xstrdup.c

## Purpose
Implements a fail-fast string duplication helper using libiberty allocation macros.

## Important APIs/Data Structures
Public API: `char *xstrdup (const char *s)`. It uses `XNEWVEC(char, len)` to allocate and `memcpy` to copy.

## Control Flow
The function computes `strlen(s) + 1`, allocates that many bytes with `XNEWVEC`, copies the full string including the terminator, and returns the new buffer.

## Dependencies
Includes `config.h`, system string headers, `ansidecl.h`, and `libiberty.h`.

## Integration Points
This is the non-null-returning counterpart to `strdup.c`, suitable for internal code that prefers fatal OOM handling.

## Risks
The only meaningful failure mode is process termination via `xmalloc`. As with any raw duplication helper, ownership transfer is entirely the caller's responsibility.

## Test/Build Signals
No tests are included in the listed files. It is a direct policy wrapper around standard string duplication.
