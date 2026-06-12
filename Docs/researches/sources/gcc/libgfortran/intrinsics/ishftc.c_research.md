# Research: sources/gcc/libgfortran/intrinsics/ishftc.c

## Purpose
This file implements the `ISHFTC` intrinsic for 32-bit, 64-bit, and optionally 128-bit integers.

## Important APIs/Data Structures
The exports are `ishftc4`, `ishftc8`, and optionally `ishftc16`. Each routine computes a circular bit shift on the low-order `size` bits of the input value.

## Control Flow
Negative shifts are normalized by adding `size`, and no-op cases (`shift == 0` or `shift == size`) return early. Each function then builds a low-bit mask, extracts the participating bits, rotates them by combining left and right shifts, and merges the rotated portion back with the untouched upper bits. Full-width masks are special-cased to avoid undefined C shifts by the word size.

## Dependencies
It depends on `libgfortran.h` and unsigned companion integer types such as `GFC_UINTEGER_4`.

## Integration Points
This is a direct runtime implementation of a bit intrinsic; unlike many descriptor-heavy files, it is scalar and self-contained.

## Risks
Correctness depends on careful avoidance of undefined shift counts in C, which the implementation explicitly handles. There is no local validation that `size` itself is within the legal bit-width range, so callers rely on front-end/runtime contract enforcement.

## Test/Build Signals
Tests should cover positive and negative shifts, full-width rotations, small `size` values, and all supported integer kinds.
