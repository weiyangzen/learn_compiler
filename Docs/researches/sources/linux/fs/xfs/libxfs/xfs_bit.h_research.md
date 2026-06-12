# Research: sources/linux/fs/xfs/libxfs/xfs_bit.h

## Purpose

This header declares and defines XFS bit manipulation helpers for masks, high/low set-bit discovery, bitmap emptiness, contiguous set-bit counting, and next-set-bit scanning.

## Important APIs/Data Structures

- `xfs_mask64hi(int n)` returns a 64-bit mask with the high `n` bits set.
- `xfs_mask32lo(int n)` and `xfs_mask64lo(int n)` return low-bit masks for 32-bit and 64-bit values.
- `xfs_highbit32` and `xfs_highbit64` return the highest set bit index, or `-1` when no bits are set.
- `xfs_lowbit32` and `xfs_lowbit64` return the lowest set bit index, or `-1` when no bits are set.
- External declarations expose `xfs_bitmap_empty`, `xfs_contig_bits`, and `xfs_next_bit` from `xfs_bit.c`.

## Control Flow

The inline high-bit helpers wrap `fls` and `fls64`, subtracting one to convert count-style results to zero-based bit indexes. The low-bit helpers wrap `ffs`; the 64-bit version checks the low 32 bits first and then the high 32 bits, adding 32 to the high-half result. Mask helpers produce simple shifts from all-ones or one-bit values.

## Dependencies

The header depends on integer types, `uint`, and platform bit primitives `fls`, `fls64`, and `ffs`. External bitmap declarations depend on the implementation in `xfs_bit.c`.

## Integration Points

These helpers centralize bit operations for XFS code and are included by implementation files needing native bitmap scanning or bit-index utilities. The remote attr file includes this header through its dependency stack, and other allocation or format code can use the same routines for compact bit logic.

## Risks

The mask helpers assume valid `n` values; shifting by the bit width or by negative counts would be undefined in C. `xfs_mask32lo(32)` and `xfs_mask64lo(64)` are therefore unsafe unless callers avoid full-width requests. The low/high bit helpers return `-1` for zero, so callers must not use the result as an unsigned index without checking.

## Test/Build Signals

Tests should cover zero inputs, one-bit inputs, high-bit and low-bit edge positions, mixed 64-bit values with only high-half bits set, and mask generation for representative nonzero widths. Compiler warnings or UBSAN around invalid shift counts would be important signals for misuse of the mask helpers.
