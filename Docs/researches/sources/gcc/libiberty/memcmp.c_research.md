# Research: sources/gcc/libiberty/memcmp.c

## Purpose
Provides a fallback bytewise `memcmp`.

## Important APIs/Data Structures
Exports `memcmp(const void *str1, const void *str2, size_t count)`. There are no custom data structures.

## Control Flow
The function compares bytes sequentially until a difference is found or the count reaches zero, then returns `-1`, `0`, or `1` based on unsigned-byte ordering.

## Dependencies
Depends only on `ansidecl.h` and `stddef.h`.

## Integration Points
Used as a replacement implementation when the target C library lacks a usable `memcmp`.

## Risks
It intentionally returns only sign information, not the exact byte difference some callers may incidentally observe with libc implementations. Performance is purely scalar.

## Test/Build Signals
No self-tests are present. Basic ordering semantics are the main thing to validate.
