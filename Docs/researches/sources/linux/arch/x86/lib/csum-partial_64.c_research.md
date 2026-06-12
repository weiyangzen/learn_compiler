# Research: sources/linux/arch/x86/lib/csum-partial_64.c

## Purpose
Implements the 64-bit x86 software checksum routine optimized for common networking sizes, especially IPv6 headers, and provides a simple IP checksum wrapper.

## Important APIs/Data Structures
- `csum_finalize_sum()` folds a 64-bit accumulator into an unfolded `__wsum`.
- `update_csum_40b()` adds five 64-bit words with carry, matching the hot 40-byte IPv6-header case.
- Public exports are `csum_partial()` and `ip_compute_csum()`.

## Control Flow
- `csum_partial()` starts from an incoming sum, processes two 40-byte chunks in parallel when possible for instruction-level parallelism, then handles a single 40-byte chunk, 32/16/8-byte tails, and finally a zero-padded sub-8-byte trailer.
- `ip_compute_csum()` simply folds the result of `csum_partial(buff, len, 0)`.

## Dependencies
- Includes `asm/checksum.h` and `asm/word-at-a-time.h` for checksum types and `load_unaligned_zeropad()`.
- Uses inline assembly for add-with-carry accumulation.

## Integration Points
- Selected when 64-bit x86 uses architecture-specific checksum support rather than `CONFIG_GENERIC_CSUM`.
- Serves networking and protocol code needing software checksum fallback.

## Risks
- Performance-oriented special cases for 40-byte chunks and tail padding must remain checksum-equivalent to the generic algorithm.
- Inline assembly ties correctness to carry propagation and unaligned-tail handling.

## Test/Build Signals
- Built conditionally via `arch/x86/lib/Makefile`.
- Exported symbols are validated indirectly by networking checksum tests and protocol self-checks.
