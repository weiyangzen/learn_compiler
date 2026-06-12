# Research: sources/linux/include/crypto/internal/ecc.h

## Purpose
This header declares the kernel crypto ECC arithmetic and key-management helpers used by ECDH, ECDSA, and related asymmetric algorithms.

## Important APIs and Data Structures
It defines curve digit constants, `ECC_MAX_BYTES`, `ECC_POINT_INIT()`, and `struct ecdsa_raw_sig`. Public internal helpers include digit conversion, private-key generation and validation, public-key generation, ECDH shared-secret computation, partial/full public-key validation, VLI arithmetic, point allocation/free, point-at-infinity checks, Shamir multiplication, and ECDSA templates.

## Control Flow
Callers convert byte strings into little-endian digit arrays, validate private keys against curve order, derive public points, and run scalar multiplication for ECDH or ECDSA verification. Signature templates parse raw signature forms and use VLI and point helpers to compute verification equations.

## Dependencies
The header depends on `crypto/ecc_curve.h` for curve definitions and Linux unaligned access helpers. It also exports crypto template declarations for ECDSA encodings.

## Integration Points
ECDH, ECDSA, key parsers, and public-key verification use this API. The VLI helpers are shared low-level arithmetic used by higher-level ECC code.

## Risks
ECC code is highly sensitive to endian conversion, digit count, curve ID, invalid points, zero scalars, and side-channel characteristics. Partial validation is cheaper but not equivalent to full validation, so callers must choose appropriately for their threat model.

## Test and Build Signals
Signals include ECDH and ECDSA known-answer tests on P-192/P-256/P-384/P-521, invalid-key rejection, endian conversion tests, and successful registration of the X9.62 and P1363 ECDSA templates.
