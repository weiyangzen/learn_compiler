# Research: sources/linux/lib/crypto/arm64/poly1305-armv8.pl

## Purpose

This Perl perlasm generator emits arm64 Poly1305 assembly, including scalar integer and NEON accelerated block processing plus final tag emission.

## Important APIs/Data Structures

For kernel builds it maps generated `poly1305_init` to `poly1305_block_init` and `poly1305_blocks` to `poly1305_blocks_arm64`. It also emits `poly1305_emit()` and `poly1305_blocks_neon()`. The generated code stores accumulator limbs, clamped key material, radix state, and precomputed key powers in `struct poly1305_block_state`.

## Control Flow

Generated initialization zeroes the accumulator, clamps the key, and stores key material. Scalar block processing converts accumulator radix when needed, absorbs 16-byte blocks with the pad bit, multiplies by `r`, reduces modulo `2^130 - 5`, and stores state. The NEON path handles larger inputs, initializes key-power tables lazily, processes blocks in vectorized batches, and converts back for final emission.

## Dependencies

It depends on Perl, `arm-xlate.pl`, arm64 assembler support, and kernel build definitions that rename OpenSSL-style symbols for kernel use.

## Integration Points

`sources/linux/lib/crypto/arm64/poly1305.h` declares the generated symbols and dispatches block processing between `poly1305_blocks_arm64()` and `poly1305_blocks_neon()`.

## Risks

Radix conversion, key clamping, lazy power-table initialization, and final reduction are high-risk. The NEON path must preserve ABI-required vector registers and be called only under a SIMD guard.

## Test and Build Signals

Signals include successful perlasm generation, Poly1305 RFC test vectors, messages crossing the NEON threshold, final tag tests with partial blocks, and scalar/NEON parity.
