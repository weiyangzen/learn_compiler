# Research: sources/gcc/libiberty/memmove.c

## Purpose
Implements `memmove` by delegating to `bcopy`.

## Important APIs/Data Structures
Exports `memmove(void *s1, const void *s2, size_t n)`. No data structures are defined.

## Control Flow
The function forwards to `bcopy(s2, s1, n)` and returns `s1`.

## Dependencies
Depends on an external `bcopy` declaration plus `ansidecl.h` and `stddef.h`.

## Integration Points
Used as a standard-conforming overlap-safe move operation on systems where `bcopy` exists but `memmove` does not.

## Risks
Correctness is delegated entirely to the host `bcopy`. Performance is host-dependent and likely inferior to optimized libc `memmove`.

## Test/Build Signals
No local tests are present. Overlap cases are the essential semantic check.
