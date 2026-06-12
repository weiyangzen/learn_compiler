# Research: sources/linux/include/crypto/drbg.h

## Purpose
Defines DRBG core metadata, state, operation callbacks, test-data hooks, flags, and RNG helper wrappers.

## Important APIs/Data Structures
Important macros/constants include `_DRBG_H`, `DRBG_CTR`, `DRBG_HMAC`, `DRBG_HASH`, `DRBG_TYPE_MASK`, `DRBG_STRENGTH128`, `DRBG_STRENGTH192`, `DRBG_STRENGTH256`, `DRBG_STRENGTH_MASK`. Important data structures/types include `drbg_state`, `drbg_core`, `drbg_state_ops`, `drbg_test_data`, `drbg_seed_state`, `drbg_prefixes`. Important callable APIs include `drbg_statelen`, `drbg_blocklen`, `drbg_keylen`, `drbg_max_request_bytes`, `drbg_max_addtl`, `drbg_max_requests`, `crypto_drbg_get_bytes_addtl`, `crypto_drbg_get_bytes_addtl_test`, `crypto_drbg_reset_test`.

## Control Flow
The RNG API calls reset and generate operations through `drbg_state_ops`; helpers pass personalization, additional input, and test entropy into the DRBG state. Inline accessors derive state, block, key, and request limits from the selected core.

## Dependencies
Direct includes are `linux/random.h`, `linux/scatterlist.h`, `crypto/hash.h`, `crypto/skcipher.h`, `linux/module.h`, `linux/crypto.h`, `linux/slab.h`, `crypto/internal/drbg.h`, `crypto/internal/rng.h`, `crypto/rng.h`, `linux/fips.h`, `linux/mutex.h`.

## Integration Points
Kernel RNG crypto providers for CTR, HMAC, and hash DRBG variants.

## Risks
Seed state transitions, reseed counters, entropy handling, and maximum request sizes are compliance and security sensitive.

## Test/Build Signals
NIST DRBG known-answer tests, reseed tests, and RNG API tests are required signals.
