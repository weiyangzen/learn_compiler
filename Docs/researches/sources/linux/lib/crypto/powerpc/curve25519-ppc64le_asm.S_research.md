# Research: sources/linux/lib/crypto/powerpc/curve25519-ppc64le_asm.S

## Purpose

`curve25519-ppc64le_asm.S` implements low-level X25519 field arithmetic for ppc64le using 5 51-bit limbs. It accelerates multiplication, squaring, scalar multiplication support routines, serialization, and constant-time conditional swaps.

## Important APIs and Data Structures

- Exported symbols: `x25519_fe51_mul`, `x25519_fe51_sqr`, `x25519_fe51_mul121666`, `x25519_fe51_sqr_times`, `x25519_fe51_frombytes`, `x25519_fe51_tobytes`, and `x25519_cswap`.
- The field element layout is `fe51`, five little-endian 64-bit limbs each carrying up to 51 bits.
- Reduction code folds carries modulo `2^255 - 19`.
- The assembly uses scalar 64-bit multiply-high/low instructions and explicit carry chains.

## Control Flow

Multiplication and squaring load field limbs, compute full products with `mulld`/`mulhdu`, apply the Curve25519 reduction rule by multiplying wrapped terms by 19, and normalize into five limbs. `x25519_fe51_sqr_times()` repeats squaring for exponentiation chains. `frombytes` and `tobytes` convert between 32-byte encoded field elements and the 51-bit limb layout. `x25519_cswap()` conditionally swaps two field elements using a mask derived from the input bit.

## Dependencies

The file depends on ppc64le ABI conventions and `linux/linkage.h` symbol macros. It is tightly paired with `curve25519.h`, which supplies the Montgomery ladder and calls these primitives.

## Integration Points

`sources/linux/lib/crypto/powerpc/curve25519.h` declares these routines and maps generic-looking field macros such as `fmul` and `fsqr` to them. The public arch hooks `curve25519_arch()` and `curve25519_base_arch()` ultimately depend on these primitives.

## Risks

Correctness depends on exact carry propagation, final reduction, and canonical byte conversion. Constant-time behavior is critical for scalar multiplication; data-dependent branches or memory access in `x25519_cswap()` or arithmetic paths would be a security regression. ABI register preservation is also high risk.

## Test and Build Signals

Build signals include ppc64le assembler acceptance and linkage with the Curve25519 wrapper. Runtime signals include RFC7748 X25519 test vectors, randomized comparison with the generic implementation, scalar-base tests, and constant-time review or tooling focused on conditional swap and limb reduction.
