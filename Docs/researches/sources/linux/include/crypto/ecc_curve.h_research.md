# Research: sources/linux/include/crypto/ecc_curve.h

## Purpose
Declares ECC point and curve descriptors plus curve lookup helpers.

## Important APIs/Data Structures
Important macros/constants include `_CRYTO_ECC_CURVE_H`. Important data structures/types include `ecc_point`, `ecc_curve`. Important callable APIs include `ecc_get_curve`, `ecc_get_curve25519`.

## Control Flow
ECC code requests a named curve descriptor, then uses the returned prime/order/generator parameters and point width for arithmetic elsewhere.

## Dependencies
Direct includes are `linux/types.h`.

## Integration Points
ECDH, ECDSA, and generic ECC arithmetic code.

## Risks
Curve parameters are immutable constants; a wrong pointer or digit length invalidates all cryptographic operations.

## Test/Build Signals
ECC known-answer tests for each curve validate the descriptors.
