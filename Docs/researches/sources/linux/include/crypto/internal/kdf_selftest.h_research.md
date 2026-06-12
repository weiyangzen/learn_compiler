# Research: sources/linux/include/crypto/internal/kdf_selftest.h

## Purpose
This header defines a compact test-vector structure and helper declaration for KDF self-tests that use keyed hash transforms and segmented input.

## Important APIs and Data Structures
`struct kdf_testvec` stores key material, expected output, and `struct kvec` arrays for input segments. The inline/test helper validates a KDF implementation against vectors using `struct crypto_shash`.

## Control Flow
KDF implementation tests allocate or receive a keyed shash transform, set the test key, feed the listed input vectors, generate output, and compare with expected bytes.

## Dependencies
The header depends on public hash APIs and Linux `uio` vectors.

## Integration Points
SP800-108 and other KDF code can use this structure for built-in crypto self-tests. It provides a shared format for test vectors independent of a specific KDF implementation.

## Risks
Test vectors with segmented input must preserve exact ordering and lengths. A weak comparison or missing key setup would allow broken KDF implementations through self-test.

## Test and Build Signals
Signals are successful KDF self-tests at algorithm registration time, failures on deliberately altered vectors, and builds with the relevant KDF and hash algorithms enabled.
