# Research: sources/gcc/libiberty/memchr.c

## Purpose
Supplies a fallback `memchr` implementation.

## Important APIs/Data Structures
Exports `memchr(const void *src_void, int c, size_t length)`. No data structures are defined.

## Control Flow
The function linearly scans `length` bytes, comparing each byte against `c`, and returns a pointer to the first match or `NULL`.

## Dependencies
Depends only on `ansidecl.h` and `stddef.h`.

## Integration Points
Acts as a libc compatibility replacement where `memchr` is missing or unsuitable.

## Risks
The implementation is simple but unoptimized compared with modern libc vectorized versions.

## Test/Build Signals
No self-test exists. Functional correctness is straightforward and typically validated indirectly by users of the routine.
