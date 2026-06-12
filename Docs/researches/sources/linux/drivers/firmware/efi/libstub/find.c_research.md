# Research: sources/linux/drivers/firmware/efi/libstub/find.c

## Purpose

This file provides compact `_find_next_bit()` and `_find_next_zero_bit()` implementations for the EFI stub environment. It supplies bitmap scanning without depending on the full kernel lib implementation.

## Important APIs/Data Structures

- `FIND_NEXT_BIT()` is a macro parameterized by the word fetch expression and bit munging operation.
- `_find_next_bit()` scans for set bits in an unsigned-long bitmap.
- `_find_next_zero_bit()` scans for clear bits by inverting fetched words.
- The implementation uses `BIT_WORD`, `BITMAP_FIRST_WORD_MASK`, `__ffs`, and word-sized iteration.

## Control Flow

Both exported helpers mask off bits before the requested start offset, then advance word by word until a nonzero candidate word is found or the end is reached. The final result is clamped to `nbits`, so callers can safely use the return value as either a bit index or end sentinel.

## Dependencies

It depends only on small kernel bitmap/math/minmax headers and compiler-provided word operations. It is suitable for the restricted stub build where normal kernel text may not be linked.

## Integration Points

The unaccepted-memory helper uses set-bit range iteration that ultimately relies on bitmap scanning primitives. Any other libstub code needing bitmap traversal can link these minimal symbols instead of full kernel lib/bitmap code.

## Risks

Off-by-one errors in start masking or `nbits` clamping would lead to missed or out-of-range bitmap entries. The macro assumes native-endian in-memory bitmaps matching Linux bitmap conventions. It does not handle concurrent mutation; callers must own their bitmap state.

## Test/Build Signals

Build signals are unresolved-symbol-free EFI stub links when bitmap helpers are used. Behavioral checks include scanning empty/full bitmaps, non-word-aligned sizes, starts inside a word, and `start >= nbits` cases.
