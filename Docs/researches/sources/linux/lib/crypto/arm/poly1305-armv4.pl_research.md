# Research: sources/linux/lib/crypto/arm/poly1305-armv4.pl

## Purpose
This Perl perlasm script generates ARM assembly for Poly1305 core operations. It emits scalar ARM routines and, for ARMv7-capable builds, NEON routines for faster block processing.

## Important APIs/data structures
Generated public symbols include `poly1305_init` mapped to `poly1305_block_init` in-kernel, `poly1305_blocks` mapped to `poly1305_blocks_arm`, `poly1305_emit`, and `poly1305_blocks_neon`. It operates on a Poly1305 block state containing hash limbs, clamped key limbs, base conversion state, and NEON precomputed key powers.

## Control flow
The script selects output mode and optional translator, then emits assembly text. `poly1305_init` clears hash state, clamps and stores the key, and initializes metadata. `poly1305_blocks` processes 16-byte blocks in scalar arithmetic and can convert between radix representations. `poly1305_emit` reduces the accumulator, conditionally subtracts the modulus, adds the nonce, and writes the tag. The NEON section precomputes key powers, converts state to base 2^26, and hashes batches when length is at least 64 bytes, falling back to scalar for smaller inputs.

## Dependencies
It depends on Perl, optional `arm-xlate.pl`, kernel defines for ARM architecture level, Thumb2 flags, and the Poly1305 state layout expected by C headers.

## Integration points
The Makefile generates `arm/poly1305-core.S` from this script and applies ARM/Thumb/NEON assembler flags. `arm/poly1305.h` declares the generated kernel symbols.

## Risks
Generated assembly is sensitive to output flavor, ARM architecture defines, and kernel symbol remapping. Scalar/NEON radix conversion and partial-block fallback paths are easy to break. Generated files must be cleaned and rebuilt when flags change.

## Test/build signals
Signals include successful perlasm generation, assembly under ARMv4 through ARMv7/Thumb2 modes, and Poly1305 known-answer tests covering scalar and NEON, short messages, long messages, and final tag emission.
