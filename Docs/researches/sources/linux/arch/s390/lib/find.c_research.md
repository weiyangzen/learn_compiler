# Research: sources/linux/arch/s390/lib/find.c

## Purpose
This file implements bit-search helpers for s390’s MSB0 bit numbering convention, where hardware bitmaps are naturally scanned from the most-significant-bit side.

## Important APIs/Data Structures
It exports `find_first_bit_inv()` and `find_next_bit_inv()`. Both rely on `__fls()` but invert the position within each machine word to match the MSB0 numbering model.

## Control Flow
Each function scans whole words first, then handles a partial trailing word with masking. When a non-zero word is found, the return value is computed as the base offset plus the inverted `__fls()` position. `find_next_bit_inv()` also masks off bits before the requested starting offset.

## Dependencies
It depends on generic Linux bitops and compiler support, but the semantics are s390-specific because of the bit numbering convention described in the file header.

## Integration Points
These exported helpers are available to other s390 subsystems that need to scan hardware-owned or architecture-defined bitmaps without reversing every word manually.

## Risks
The main risk is semantic confusion: these helpers are intentionally not generic little-endian/LSB-first bit scans. Callers must know they are using MSB0 numbering.

## Test/Build Signals
Build coverage is straightforward through the always-built s390 library set. Runtime correctness depends on users seeing expected bit positions in hardware-facing bitmap consumers.
