# Research: sources/linux/include/crypto/hash.h

## Purpose
Defines the synchronous and asynchronous hash API: request descriptors, algorithm callbacks, transform helpers, request allocation, import/export, and digest/update/final dispatch.

## Important APIs/Data Structures
Important macros/constants include `_CRYPTO_HASH_H`, `CRYPTO_AHASH_REQ_VIRT`, `CRYPTO_AHASH_REQ_PRIVATE`, `HASH_ALG_COMMON`, `HASH_MAX_DIGESTSIZE`, `HASH_STATE_AND_BLOCK`, `HASH_MAX_STATESIZE`, `S390_SHA_CTX_SIZE`, `SHA3_224_S390_DESCSIZE`, `HASH_MAX_DESCSIZE`, `MAX_SYNC_HASH_REQSIZE`, `SHASH_DESC_ON_STACK`, `HASH_REQUEST_ON_STACK`, `HASH_REQUEST_CLONE`. Important data structures/types include `crypto_ahash`, `hash_alg_common`, `ahash_request`, `ahash_alg`, `shash_desc`, `shash_alg`, `crypto_shash`. Important callable APIs include `__aligned`, `ahash_req_on_stack`, `__crypto_ahash_cast`, `crypto_alloc_ahash`, `crypto_clone_ahash`, `crypto_ahash_tfm`, `crypto_free_ahash`, `crypto_has_ahash`, `crypto_ahash_alg_name`, `crypto_ahash_driver_name`, `crypto_ahash_blocksize`, `__crypto_hash_alg_common`, `crypto_hash_alg_common`, `crypto_ahash_digestsize`, `crypto_ahash_statesize`, `crypto_ahash_get_flags`.

## Control Flow
A hash user allocates an ahash or shash transform, sets an optional key, initializes a request/descriptor, streams input with update, and obtains output with final/finup/digest. Algorithm providers register callback tables describing state size, digest size, and request context.

## Dependencies
Direct includes are `linux/crypto.h`, `linux/scatterlist.h`, `linux/slab.h`, `linux/string.h`.

## Integration Points
All kernel hash, HMAC, CMAC, digest, and hardware hash drivers; scatterlist and virtual-address hash users.

## Risks
State export/import size, partial block buffering, keyed-hash ordering, and async completion rules are subtle. Drivers must not touch result buffers in callbacks where the contract forbids it.

## Test/Build Signals
Crypto hash selftests, HMAC tests, export/import tests, and async completion/backlog tests validate this API.
