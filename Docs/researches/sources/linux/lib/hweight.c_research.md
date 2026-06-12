# Research: sources/linux/lib/hweight.c

## Purpose

This file implements software Hamming weight helpers for 8-, 16-, 32-, and 64-bit words. These are fallback population-count routines used when architecture-specific bit-count instructions or inline implementations are unavailable or unsuitable.

## Important APIs/Data Structures

- `__sw_hweight32(unsigned int w)` counts set bits in a 32-bit value.
- `__sw_hweight16(unsigned int w)` counts set bits in the low 16 bits.
- `__sw_hweight8(unsigned int w)` counts set bits in the low 8 bits.
- `__sw_hweight64(__u64 w)` counts set bits in a 64-bit value, using either two 32-bit calls or a native 64-bit SWAR sequence depending on `BITS_PER_LONG`.
- `CONFIG_ARCH_HAS_FAST_MULTIPLIER` selects multiply-based final reduction for 32- and 64-bit paths.

## Control Flow

Each routine uses SWAR bit-parallel arithmetic: subtract paired bits, sum two-bit groups, sum four-bit groups, then reduce wider lanes until the final byte contains the population count. The 64-bit function delegates to two 32-bit counts when `BITS_PER_LONG == 32`; on 64-bit longs it uses the wider same-style sequence.

## Dependencies

- Includes `<linux/bitops.h>` for bit operation context and `BITS_PER_LONG`.
- Includes `<asm/types.h>` for `__u64`.
- Exports each helper symbol for common kernel use.

## Integration Points

- These functions back generic hweight/popcount APIs when not replaced by architecture-specific implementations.
- Exported symbols allow modules and core code to use the software helpers directly or through wrappers.

## Risks

- The functions assume unsigned arithmetic and constants sized correctly for the active word width.
- `__sw_hweight64()` has compile-time branches for 32- and 64-bit `BITS_PER_LONG`; unusual word sizes are not handled.
- Performance depends on whether multiplication is fast enough for `CONFIG_ARCH_HAS_FAST_MULTIPLIER`.

## Test/Build Signals

- Build coverage should include configurations with and without `CONFIG_ARCH_HAS_FAST_MULTIPLIER`, and both 32- and 64-bit long widths.
- Runtime validation is straightforward against known popcounts: zero, all ones, alternating masks, and single-bit values.
- No in-file self-test exists.
