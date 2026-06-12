# Research: sources/linux/include/crypto/engine.h

## Purpose
Declares the crypto engine queueing framework for hardware drivers across AEAD, ahash, akcipher, kpp, and skcipher algorithms.

## Important APIs/Data Structures
Important macros/constants include `_CRYPTO_ENGINE_H`. Important data structures/types include `crypto_engine`, `device`, `crypto_engine_op`, `aead_engine_alg`, `ahash_engine_alg`, `akcipher_engine_alg`, `kpp_engine_alg`, `skcipher_engine_alg`. Important callable APIs include `crypto_transfer_aead_request_to_engine`, `crypto_transfer_akcipher_request_to_engine`, `crypto_transfer_hash_request_to_engine`, `crypto_transfer_kpp_request_to_engine`, `crypto_transfer_skcipher_request_to_engine`, `crypto_finalize_aead_request`, `crypto_finalize_akcipher_request`, `crypto_finalize_hash_request`, `crypto_finalize_kpp_request`, `crypto_finalize_skcipher_request`, `crypto_engine_start`, `crypto_engine_stop`, `crypto_engine_alloc_init`, `crypto_engine_alloc_init_and_set`, `crypto_engine_exit`, `crypto_engine_register_aead`.

## Control Flow
Drivers allocate/start an engine, register engine-backed algorithm wrappers, transfer requests into the engine queue, execute per-request `do_one_request`, and finalize through family-specific completion helpers.

## Dependencies
Direct includes are `crypto/aead.h`, `crypto/akcipher.h`, `crypto/hash.h`, `crypto/kpp.h`, `crypto/skcipher.h`, `linux/types.h`.

## Integration Points
Hardware crypto drivers and the crypto request API families.

## Risks
Queue lifecycle, request completion, runtime PM, and stop/unregister ordering are concurrency-sensitive.

## Test/Build Signals
Hardware-driver selftests, async completion tests, suspend/resume, and module unload validate use.
