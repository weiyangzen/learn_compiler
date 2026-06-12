# Research: sources/linux/drivers/firmware/efi/libstub/bitmap.c

## Purpose
This file provides minimal `__bitmap_set()` and `__bitmap_clear()` implementations for EFI stub code that cannot rely on the full kernel bitmap library.

## Important APIs/Data Structures
The two APIs are `__bitmap_set(unsigned long *map, unsigned int start, int len)` and `__bitmap_clear(...)`. They operate on ordinary unsigned-long bitmap words using `BIT_WORD()`, `BITS_PER_LONG`, `BITMAP_FIRST_WORD_MASK()`, and `BITMAP_LAST_WORD_MASK()`.

## Control Flow
Each function locates the first bitmap word, computes how many bits remain in that word, applies a first-word mask, loops over full words, and finally applies a masked update for any trailing partial word.

## Dependencies
The file depends only on `linux/bitmap.h` macros and is built into libstub when unaccepted-memory bitmap support is needed.

## Integration Points
`libstub/Makefile` includes `bitmap.o` under `CONFIG_UNACCEPTED_MEMORY`. The functions support early EFI stub memory acceptance/tracking code without pulling in broader kernel infrastructure.

## Risks
Inputs must describe a valid bitmap range; there is no bounds checking. Off-by-one errors in masks would corrupt adjacent bits, so first/last word handling is the core correctness concern.

## Test/Build Signals
Build signal is successful libstub compilation with `CONFIG_UNACCEPTED_MEMORY`. Unit-style validation should cover ranges starting and ending inside one word, crossing word boundaries, and full-word aligned ranges.
