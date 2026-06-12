# Research: sources/linux/arch/m68k/lib/memmove.c

## Purpose
This file provides an overlap-safe `memmove()` implementation specialized for m68k alignment behavior.

## Important APIs/data structures
The core API is `void *memmove(void *dest, const void *src, size_t n)`. Internally it chooses forward or backward copy direction and uses byte/word/long transfers.

## Control flow
After a zero-length fast return, the function compares `dest` and `src`. For forward-safe copies it peels misalignment, optionally falls back to byte copies on 68000 odd-aligned sources, then copies longwords and tail bytes. For overlapping backward copies it adjusts pointers to the end of the range and mirrors the same logic in reverse order.

## Dependencies
It depends on `<linux/string.h>` and `CONFIG_M68000` for the odd-alignment special case.

## Integration points
The m68k arch library builds this unconditionally and uses it anywhere overlap-safe memory moves are required in kernel code.

## Risks
Backward-copy correctness is the main semantic difference from `memcpy()`. Off-by-one or alignment mistakes here would show up as subtle overlap corruption.

## Test/build signals
Runtime validation is correct behavior on overlapping ranges in both directions and on odd/even alignments. Build coverage is straightforward because the function is always compiled.
