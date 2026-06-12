# Research: sources/gcc/libiberty/mempcpy.c

## Purpose
Implements GNU `mempcpy`, which copies bytes and returns a pointer to the end of the written region.

## Important APIs/Data Structures
Exports `mempcpy(void *dst, const void *src, size_t len)`. It depends on `memcpy`.

## Control Flow
The function calls `memcpy(dst, src, len)` and returns `((char *)result) + len`.

## Dependencies
Depends on `memcpy`, `ansidecl.h`, and `stddef.h`.

## Integration Points
Useful for callers building buffers incrementally without separately recomputing the end pointer after each copy.

## Risks
It inherits all semantic assumptions from the available `memcpy`, including the expectation of non-overlapping regions.

## Test/Build Signals
No self-test is present. Verification is mostly about pointer arithmetic and basic copy semantics.
