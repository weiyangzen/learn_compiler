# Research: sources/linux/include/crypto/skcipher.h

## Purpose
This public header defines the symmetric key cipher API for scatterlist-based asynchronous skciphers, synchronous wrappers, and linear skciphers.

## Important APIs and Data Structures
`struct skcipher_request` holds crypt length, IV, source/destination scatterlists, async request state, and private context. `struct crypto_skcipher`, `struct crypto_sync_skcipher`, and `struct crypto_lskcipher` are transform handles. `struct skcipher_alg_common`, `struct skcipher_alg`, and `struct lskcipher_alg` define provider callbacks and properties such as key sizes, IV size, chunk size, and state size. Request allocation, callback setup, crypt setup, setkey, encrypt/decrypt, export/import, and linear encrypt/decrypt helpers form the main API.

## Control Flow
Consumers allocate a transform, set a key, allocate or stack-create requests, set callbacks and scatterlists, then call encrypt or decrypt. Async operations complete via the crypto callback. Linear skcipher users pass contiguous buffers plus IV/state and receive leftover-byte counts for non-final updates.

## Dependencies
The header depends on Linux crypto core, atomics, container helpers, slab allocation, string helpers, and scatterlists.

## Integration Points
Block cipher modes, disk encryption, networking, AF_ALG, AEAD constructions, and hardware crypto drivers all use this API. Internal skcipher headers extend it for registration, templates, and scatterlist walking.

## Risks
IV size, chunk size, state export/import, and scatterlist lifetime must be correct for security and memory safety. Async requests require buffers to remain valid until completion. On-stack sync requests are limited by `MAX_SYNC_SKCIPHER_REQSIZE`.

## Test and Build Signals
Signals include crypto skcipher self-tests, async callback tests, in-place and out-of-place scatterlist tests, key length validation, export/import round trips, and linear skcipher partial-update tests.
