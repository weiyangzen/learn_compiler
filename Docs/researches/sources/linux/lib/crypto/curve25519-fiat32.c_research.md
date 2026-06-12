# Research: sources/linux/lib/crypto/curve25519-fiat32.c

## Purpose

`curve25519-fiat32.c` is the 32-bit generic Curve25519 implementation, using Fiat-style field arithmetic over 10 25/26-bit limbs and the Montgomery ladder.

## Important APIs and Data Structures

- `fe` and `fe_loose` represent field elements with tighter or looser limb bounds.
- `fe_frombytes()` and `fe_tobytes()` convert between 32-byte little-endian encodings and limb form.
- Field helpers include add, subtract, multiply, square, invert, conditional swap, and multiplication by 121666.
- `curve25519_generic()` is the exported generic scalar-multiplication implementation selected on platforms without the 64-bit HACL path.

## Control Flow

The public routine copies and clamps the scalar, decodes the input point, initializes Montgomery ladder variables, then scans scalar bits from high to low. For each bit it uses constant-time conditional swaps, point add/double formulas, and field reduction helpers. After the ladder, it inverts the Z coordinate, multiplies by X to obtain affine output, serializes the field element, and clears sensitive temporaries.

## Dependencies

The file depends on `<crypto/curve25519.h>` for key sizes and type contracts plus kernel integer types and memory clearing helpers through included headers. It is compiled as the portable fallback for targets better served by 32-bit arithmetic.

## Integration Points

`curve25519.c` calls `curve25519_generic()` when no architecture-specific implementation is selected. The implementation participates in the same public `curve25519()` and `curve25519_generate_public()` API and should match the KUnit vectors used for the wrapper.

## Risks

This code is arithmetic-bound and constant-time-sensitive. Limb bound assumptions between `fe` and `fe_loose` must hold across every helper. Scalar clamping, conditional swaps, and final reduction are correctness and side-channel boundaries. Compiler changes around `noinline` arithmetic helpers can affect stack use and generated timing behavior.

## Test and Build Signals

Build signals are successful compilation on 32-bit generic configurations. Runtime signals include `sources/linux/lib/crypto/tests/curve25519_kunit.c` matching known-answer vectors, rejecting all-zero shared secrets through the wrapper, and producing the standard base-point public key values.
