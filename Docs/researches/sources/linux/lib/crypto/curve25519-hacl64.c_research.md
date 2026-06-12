# Research: sources/linux/lib/crypto/curve25519-hacl64.c

## Purpose

`curve25519-hacl64.c` is the 64-bit generic Curve25519 implementation using HACL-derived field arithmetic with 5 51-bit limbs and `u128` intermediates.

## Important APIs and Data Structures

- Five-limb `u64` arrays represent field elements modulo `2^255 - 19`.
- Field helpers include carry propagation, multiplication, squaring, inversion, addition/subtraction with bias, scalar multiplication by constants, and formatting/contracting.
- Ladder helpers include conditional point swaps, point copy, point add/double, and the main scalar loop.
- `curve25519_generic()` is the public generic implementation for platforms with efficient 64-bit and 128-bit arithmetic.

## Control Flow

The implementation expands the input point, clamps the scalar, initializes the Montgomery ladder state, then iterates over scalar bits using constant-time swaps and differential add/double formulas. It computes the reciprocal of the final Z coordinate, multiplies by X, contracts the result to canonical 32-byte form, stores it to the output, and clears temporary scalar and point data.

## Dependencies

The file depends on Curve25519 public constants/types, kernel fixed-width integer types, `u128` support, and explicit zeroing helpers. It is selected by the generic Curve25519 build path on targets that support the arithmetic model.

## Integration Points

Like the Fiat32 version, it is hidden behind `curve25519_generic()` and reached from `curve25519.c` unless an architecture-specific implementation overrides the wrapper. Its behavior must be identical to the public API contract for both arbitrary base points and base-point public-key generation.

## Risks

Carry and reduction logic is tightly coupled to 51-bit limb bounds. Conditional swaps use mask logic and must remain branchless with respect to secret scalar bits. The implementation assumes compiler support for `u128`; mis-selection on unsupported targets would fail the build or produce inefficient code.

## Test and Build Signals

Build signals include successful compilation only on configurations that support 128-bit arithmetic. Runtime signals include Curve25519 KUnit vectors, agreement with the 32-bit generic implementation, and wrapper-level rejection of null shared secrets.
