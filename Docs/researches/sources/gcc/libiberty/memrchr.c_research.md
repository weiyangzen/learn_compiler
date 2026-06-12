# Research: sources/gcc/libiberty/memrchr.c

## Purpose
Supplies a reverse-direction memory search helper.

## Important APIs/Data Structures
Exports `memrchr(const void *src_void, int c, size_t length)`. There are no custom data structures.

## Control Flow
The function starts from the byte just past the search range, walks backward until it finds `c` or reaches the start, and returns a pointer to the last matching byte or `NULL`.

## Dependencies
Depends only on `ansidecl.h` and `stddef.h`.

## Integration Points
Acts as a libc replacement where `memrchr` is unavailable.

## Risks
Performance is linear and scalar. The code is simple, but reverse iteration over unsigned bytes is easy to get wrong, so edge cases like `length == 0` matter.

## Test/Build Signals
No self-test exists. Tests should cover zero length, first-byte match, last-byte match, and no-match cases.
