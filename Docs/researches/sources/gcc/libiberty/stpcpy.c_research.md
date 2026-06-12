# Research: sources/gcc/libiberty/stpcpy.c

## Purpose
Supplies a fallback `stpcpy` implementation for platforms that do not provide it in libc.

## Important APIs/Data Structures
Public API: `char *stpcpy (char *dst, const char *src)`. It relies only on `strlen` and `memcpy`; there are no persistent data structures.

## Control Flow
The function computes `strlen(src)`, copies `len + 1` bytes so the terminating NUL is included, and returns `dst + len`, matching GNU `stpcpy` cursor semantics.

## Dependencies
Includes `ansidecl.h` and `stddef.h`, then references external `strlen` and `memcpy`.

## Integration Points
Used by code that wants efficient chained string construction on systems lacking the libc routine.

## Risks
Buffer sizing is entirely the caller's responsibility, and the implementation inherits `memcpy`'s no-overlap requirement.

## Test/Build Signals
No in-file tests or build rules are present; the file is a straight compatibility shim.
