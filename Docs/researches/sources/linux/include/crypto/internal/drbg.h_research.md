# Research: sources/linux/include/crypto/internal/drbg.h

## Purpose
This small internal header provides DRBG utility types for byte-order conversion and linked input-string handling used by deterministic random bit generator implementations.

## Important APIs and Data Structures
`drbg_cpu_to_be32()` writes a 32-bit value in big-endian byte order without relying on unaligned stores. `struct drbg_string` represents a buffer, length, and next pointer. `drbg_string_fill()` initializes a string node.

## Control Flow
DRBG code builds chains of `drbg_string` objects for entropy, nonce, personalization, additional input, or returned bits. The generator implementation walks those chains and uses the endian helper when formatting SP800-90A counters or derivation-function inputs.

## Dependencies
The header relies on Linux integer types and is included by DRBG implementation code rather than public consumers.

## Integration Points
It supports the crypto RNG/DRBG providers that register through the kernel crypto API. Its string-chain abstraction is part of the internal flow from seeding to generation and reseeding.

## Risks
Incorrect length or next-pointer setup can omit entropy or hash/HMAC input. Endian formatting is security-sensitive for standards conformance, and the helper assumes a four-byte destination.

## Test and Build Signals
Signals include DRBG known-answer tests, reseed tests with chained input strings, and successful builds of DRBG providers across endian architectures.
