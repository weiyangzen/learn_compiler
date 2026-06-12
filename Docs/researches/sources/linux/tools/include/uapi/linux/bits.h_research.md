# Research: sources/linux/tools/include/uapi/linux/bits.h

## Purpose

`linux/bits.h` defines generic bitmask construction macros for Linux UAPI consumers.

## Important APIs and Data Structures

Important macros are `__GENMASK(h, l)`, `__GENMASK_ULL(h, l)`, and `__GENMASK_U128(h, l)`. They construct contiguous masks using `_UL`, `_ULL`, `_BIT128`, and bit-width constants supplied by surrounding UAPI headers.

## Control Flow

There is no runtime flow. Macro expansion computes masks from high and low bit indexes and the configured word width.

## Dependencies

The file is self-contained but expects includers to provide `_UL`, `_ULL`, `_BIT128`, `__BITS_PER_LONG`, and `__BITS_PER_LONG_LONG` definitions as appropriate.

## Integration Points

Many Linux UAPI headers use these helpers to define register fields, flags, and masks in a width-independent way.

## Risks

Invalid bit indexes or missing helper macros produce compile-time errors or incorrect masks. The 128-bit form depends on compiler and surrounding UAPI support for `_BIT128`.

## Test and Build Signals

Signals include compile-time constant tests for mask boundaries, 32-bit and 64-bit builds, and UAPI headers that include this file successfully in tools builds.
