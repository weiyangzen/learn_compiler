# Research: sources/linux/arch/m68k/lib/memcpy.c

## Purpose
This file provides an m68k-specific `memcpy()` optimized around alignment and, on some CPUs, unrolled assembly moves.

## Important APIs/data structures
The only exported API is `void *memcpy(void *to, const void *from, size_t n)`. It uses byte/word/long alignment handling and optional assembly for non-68000/non-ColdFire CPUs.

## Control flow
The function returns immediately on zero length, peels initial unaligned byte or word copies, falls back to byte copies on 68000 when the source is odd-aligned, then copies longwords in either a simple loop or an unrolled assembly jump-table loop, and finally handles trailing word/byte leftovers.

## Dependencies
It depends on `<linux/string.h>` and CPU-family config macros such as `CONFIG_M68000` and `CONFIG_COLDFIRE`.

## Integration points
This routine replaces or supplements generic kernel memcpy behavior on m68k and is selected unconditionally by `arch/m68k/lib/Makefile`.

## Risks
Alignment-sensitive code is easy to break and hard to diagnose because failures may appear as rare data corruption. The distinct 68000 odd-source path reflects real hardware constraints and must not be removed casually.

## Test/build signals
Runtime signals are correct copying across aligned and unaligned buffers on the supported CPU families. Build success and `EXPORT_SYMBOL(memcpy)` confirm it is the arch-provided implementation.
