# Research: sources/linux/lib/crypto/poly1305-donna64.c

## Purpose
`poly1305-donna64.c` implements the Poly1305 core arithmetic using three 44/44/42-bit limbs and 128-bit intermediates.

## Important APIs/Data Structures
- `poly1305_core_setkey()` clamps the 128-bit `r` key into 64-bit limb form.
- `poly1305_core_blocks()` consumes full blocks and updates the accumulator.
- `poly1305_core_emit()` performs final reduction, nonce addition, and MAC output.
- Uses `u128` multiplication intermediates.

## Control Flow
Setkey loads two little-endian 64-bit halves and splits them into clamped limbs, precomputing `20 * r` terms. The block loop adds message limbs plus `hibit`, multiplies by `r`, partially reduces modulo `2^130 - 5`, and stores three accumulator limbs. Emit fully carries, conditionally subtracts the modulus, optionally adds nonce limbs, folds to 128 bits, and writes two little-endian words.

## Dependencies
- Includes `crypto/internal/poly1305.h`, export, kernel, and unaligned access headers.
- Requires compiler support for the kernel `u128` type on selected builds.

## Integration Points
Provides the 64-bit scalar Poly1305 core used by the common wrapper when selected by build configuration.

## Risks
The 128-bit intermediate arithmetic and mask-based conditional subtraction are correctness and side-channel sensitive. Endianness and limb packing must match the common Poly1305 state layout.

## Test/Build Signals
Tests should use standard Poly1305 vectors, compare against the 32-bit core where both can be built, and cover final reduction near the modulus boundary.
