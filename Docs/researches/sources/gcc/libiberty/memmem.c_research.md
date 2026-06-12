# Research: sources/gcc/libiberty/memmem.c

## Purpose
Provides a fallback `memmem` implementation for searching a byte subsequence inside another byte sequence.

## Important APIs/Data Structures
Exports `memmem(const void *haystack, size_t haystack_len, const void *needle, size_t needle_len)`. There are no custom data structures.

## Control Flow
It handles the empty-needle case specially, rejects impossible searches when the haystack is shorter than the needle, then performs a naive left-to-right scan using the first byte as a quick filter and `memcmp` for the remainder.

## Dependencies
Depends on `config.h`, `string.h`, and `memcmp`.

## Integration Points
This is a straightforward compatibility helper for binary pattern searching in hosts that lack `memmem`.

## Risks
The algorithm is O(n*m) in the worst case and is not suitable for high-performance substring search workloads.

## Test/Build Signals
No self-test exists. Behavioral tests should cover empty needles, exact-length matches, and binary data with embedded NULs.
