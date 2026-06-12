# Research: sources/linux/lib/crypto/arm64/sha3.h

## Purpose

This header provides the arm64 SHA-3 architecture hooks for block absorption and the raw Keccak-f permutation.

## Important APIs/Data Structures

It defines the `have_sha3` static key and declares `sha3_ce_transform()`. Hook functions are `sha3_absorb_blocks()`, `sha3_keccakf()`, and `sha3_mod_init_arch()`.

## Control Flow

`sha3_absorb_blocks()` dispatches to the CE transform inside `scoped_ksimd()` when SHA3 instructions and SIMD are usable; otherwise it uses `sha3_absorb_blocks_generic()`. `sha3_keccakf()` uses the same CE transform by passing a zero block with the SHA3-512 block size, or falls back to `sha3_keccakf_generic()`. Initialization enables `have_sha3` from the SHA3 CPU feature.

## Dependencies

Dependencies include `<asm/simd.h>`, `<linux/cpufeature.h>`, generic SHA-3 state definitions, static keys, and the CE assembly symbol.

## Integration Points

The generic SHA-3 and SHAKE code includes this architecture hook to accelerate both absorb and permutation operations.

## Risks

The zero-block permutation trick depends on the assembly transform treating absorption plus permutation correctly. Block-size values must match those supported by the assembly.

## Test and Build Signals

Signals include SHA3 and SHAKE known-answer vectors, direct permutation tests if available, feature-gated fallback coverage, and no SIMD-context warnings.
