# Research: sources/linux/lib/crypto/poly1305-donna32.c

## Purpose
`poly1305-donna32.c` implements the Poly1305 core arithmetic using five 26-bit limbs optimized for 32-bit platforms.

## Important APIs/Data Structures
- `poly1305_core_setkey()` clamps and expands the `r` key.
- `poly1305_core_blocks()` processes full 16-byte blocks into the accumulator.
- `poly1305_core_emit()` finalizes the accumulator and writes the 16-byte MAC.
- Uses `struct poly1305_core_key` and `struct poly1305_state`.
- Precomputes `s = 5 * r` limbs for reduction terms.

## Control Flow
The key setup reads overlapping little-endian words and masks them into 26-bit limbs. The block loop adds message limbs plus `hibit`, multiplies the accumulator by `r`, partially reduces modulo `2^130 - 5`, and stores state. Emit fully carries the accumulator, conditionally subtracts the modulus with a mask, adds the nonce, and writes little-endian output.

## Dependencies
- Includes `crypto/internal/poly1305.h`, export, kernel, and unaligned access headers.

## Integration Points
Used by the generic Poly1305 wrapper through internal core function names, and exported for other Poly1305 glue code.

## Risks
Correct clamping masks and carry propagation are security-critical. The code is arithmetic-heavy and must avoid compiler transformations that break the constant-time conditional subtraction pattern.

## Test/Build Signals
Tests should use RFC7539 Poly1305 vectors, partial final block cases through the wrapper, nonce/no-nonce emit paths, and cross-checks against the 64-bit implementation.
