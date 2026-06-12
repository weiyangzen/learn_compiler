# Research: sources/linux/arch/powerpc/lib/memcmp_32.S

## Purpose
This file provides a compact 32-bit PowerPC implementation of `memcmp`.

## Important APIs/Data Structures
The only public API is the exported `memcmp` symbol. There are no custom data structures; the function operates directly on the two pointers and length.

## Control Flow
The routine first compares 4-byte words in a CTR-controlled loop. If a word differs, it returns `1` or `-1` based on the unsigned comparison result. If all whole words match, it processes an optional 2-byte tail and then a 1-byte tail. For halfword and byte tails it computes the arithmetic difference and returns it directly when nonzero.

## Dependencies
It depends only on the PowerPC assembly helper header and generic export support.

## Integration Points
This file is the 32-bit architecture backend for `memcmp`, selected through `memcmp_$(BITS).o` in the makefile when KASAN is not suppressing the architecture implementation.

## Risks
The function intentionally returns only sign information on word mismatches rather than a byte-precise difference, which is legal for `memcmp` callers that only care about ordering but is still an implementation detail worth preserving.

## Test/Build Signals
The makefile includes `memcmp_$(BITS).o` only when `CONFIG_KASAN` is not set. The symbol is exported, but there is no dedicated selftest in this directory.
