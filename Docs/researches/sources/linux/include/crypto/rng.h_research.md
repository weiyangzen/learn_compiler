# Research: sources/linux/include/crypto/rng.h

## Purpose
This public header defines the crypto RNG transform API, RNG algorithm callbacks, standard RNG helper, and FIPS-aware random byte generation paths.

## Important APIs and Data Structures
`struct rng_alg` defines generate, seed/reset, seedsize, and crypto algorithm metadata. `struct crypto_rng` wraps a crypto transform. Public helpers allocate/free RNGs, generate bytes with optional additional input, get bytes from a transform, reset/seed a transform, query seed size, and call the standard RNG.

## Control Flow
Consumers allocate an RNG transform, optionally reset it with a seed, and request output bytes. `crypto_stdrng_get_bytes()` uses `get_random_bytes()` in non-FIPS mode and `__crypto_stdrng_get_bytes()` when FIPS mode requires the crypto standard RNG path.

## Dependencies
The header depends on crypto core, atomics, container helpers, FIPS state, and Linux random APIs.

## Integration Points
DRBG providers implement `rng_alg`, while crypto consumers and protocol code use `crypto_rng_get_bytes()` or the standard RNG helper for generated randomness.

## Risks
FIPS mode changes byte generation routing. Providers must enforce seeding requirements and output lengths. Callers must not assume deterministic behavior unless using a specifically seeded DRBG for tests.

## Test and Build Signals
Signals include RNG and DRBG self-tests, FIPS and non-FIPS build/runtime paths, seed/reset behavior, output length validation, and failure propagation when no RNG is available.
