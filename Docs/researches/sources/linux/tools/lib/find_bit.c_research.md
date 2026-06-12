# Research: sources/linux/tools/lib/find_bit.c

## Purpose
Implements generic bitmap scanning helpers for tools builds when architecture-specific `find_*_bit` macros are not provided.

## Important APIs/Data Structures
Exports conditional implementations of `_find_first_bit`, `_find_first_and_bit`, `_find_first_zero_bit`, `_find_next_bit`, `_find_next_and_bit`, `_find_next_zero_bit`, and related helpers guarded by `#ifndef` feature macros. The central macros are `FIND_FIRST_BIT` and `FIND_NEXT_BIT`.

## Control Flow
The first-bit macro iterates words until a non-zero fetched word is found, then returns the word base plus `__ffs`. The next-bit macro masks off bits before `start`, scans subsequent words, and returns `size` if no match exists. Zero-bit variants invert fetched words; and-bit variants combine two bitmaps before scanning.

## Dependencies
Uses kernel-style `linux/bitops.h`, `linux/bitmap.h`, `linux/kernel.h`, `BITS_PER_LONG`, `BITMAP_FIRST_WORD_MASK`, `__ffs`, `min`, and `unlikely`.

## Integration Points
Supports tools code that shares kernel bitmap APIs, including perf and other Linux tooling components.

## Risks
Correctness depends on callers passing valid memory for all words covering `size`. Endianness and word-size assumptions must match kernel bit numbering. Start values at or beyond size must return size.

## Test/Build Signals
Tests should cover empty bitmaps, first/next set and zero bits, starts in the middle of a word, boundary sizes not divisible by word bits, two-bitmap AND scans, and 32-bit versus 64-bit word builds.
