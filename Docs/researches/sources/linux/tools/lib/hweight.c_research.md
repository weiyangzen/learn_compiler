# Research: sources/linux/tools/lib/hweight.c

## Purpose
Provides software Hamming weight helpers that count set bits in 8-, 16-, 32-, and 64-bit values.

## Important APIs/Data Structures
Exports `__sw_hweight32`, `__sw_hweight16`, `__sw_hweight8`, and `__sw_hweight64`. There are no custom data structures; each function uses bit-parallel masks and shifts.

## Control Flow
Each helper reduces bit counts in parallel: subtract shifted pairs, combine two-bit groups, fold nibbles, then accumulate bytes. When `CONFIG_ARCH_HAS_FAST_MULTIPLIER` is set, 32- and 64-bit paths use multiplication by a byte-summing constant; otherwise they use shifts and additions. The 64-bit path splits into two 32-bit calls when `BITS_PER_LONG == 32`.

## Dependencies
Includes `linux/bitops.h` and `asm/types.h` for `__u64` and word-size macros.

## Integration Points
Backs kernel-style bit counting APIs in tools builds when hardware or compiler intrinsics are unavailable.

## Risks
The 64-bit function has only explicit 32- and 64-bit `BITS_PER_LONG` branches. Configuration mismatch for fast multiplier can affect performance but not intended semantics.

## Test/Build Signals
Tests should check zero, all ones, single-bit, alternating-bit, high-bit, and random values for all widths. Build coverage should include both multiplier and non-multiplier paths and 32-bit/64-bit word sizes where possible.
