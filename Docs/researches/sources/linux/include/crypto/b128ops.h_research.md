# Research: sources/linux/include/crypto/b128ops.h

## Purpose
Provides 128-bit big-endian and little-endian block types plus XOR helpers.

## Important APIs/Data Structures
Important macros/constants include `_CRYPTO_B128OPS_H`. Important callable APIs include `be128_xor`, `le128_xor`.

## Control Flow
Inline helpers XOR high and low 64-bit halves in the requested byte-order representation.

## Dependencies
Direct includes are `linux/types.h`.

## Integration Points
GF(2^128), GCM, XTS, and block-mode code needing typed 128-bit operations.

## Risks
The types encode representation, not arithmetic endianness. Mixing `be128` and `le128` corrupts finite-field or tweak calculations.

## Test/Build Signals
Build coverage and mode known-answer tests that rely on 128-bit XOR are sufficient signals.
