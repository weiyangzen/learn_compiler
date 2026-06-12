# Research: sources/gcc/libiberty/strncmp.c

## Purpose
Supplies a compact public-domain `strncmp` fallback for environments lacking the libc routine.

## Important APIs/Data Structures
Sole API: `int strncmp (const char *s1, const char *s2, size_t n)`. There are no helper structures.

## Control Flow
The function decrements `n` while comparing unsigned bytes. It returns the first difference, returns zero if matching NUL bytes are reached before `n` expires, and otherwise returns zero when the count is exhausted.

## Dependencies
Includes `ansidecl.h` and `stddef.h`.

## Integration Points
Used as a basic string primitive and by higher-level fallbacks such as `strstr.c`.

## Risks
Semantics are strictly byte-based. There is no explicit optimization or locale support, which is intentional but worth documenting for callers expecting libc-specific tuning.

## Test/Build Signals
No in-file tests exist. The function's role as a small dependency for other compatibility shims is the main build signal.
