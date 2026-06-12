# Research: sources/linux/include/crypto/aead.h

## Purpose
Defines the authenticated-encryption-with-associated-data API for algorithms such as GCM, CCM, and authenc compositions.

## Important APIs/Data Structures
Important macros/constants include `_CRYPTO_AEAD_H`, `MAX_SYNC_AEAD_REQSIZE`, `SYNC_AEAD_REQUEST_ON_STACK`. Important data structures/types include `crypto_aead`, `scatterlist`, `aead_request`, `aead_alg`, `crypto_sync_aead`. Important callable APIs include `__crypto_aead_cast`, `crypto_alloc_aead`, `crypto_alloc_sync_aead`, `crypto_aead_tfm`, `crypto_sync_aead_tfm`, `crypto_free_aead`, `crypto_free_sync_aead`, `crypto_has_aead`, `crypto_aead_driver_name`, `crypto_aead_alg`, `crypto_aead_alg_ivsize`, `crypto_aead_ivsize`, `crypto_sync_aead_ivsize`, `crypto_aead_authsize`, `crypto_sync_aead_authsize`, `crypto_aead_alg_maxauthsize`.

## Control Flow
Callers allocate a transform, set the key and authentication tag size, prepare an `aead_request` with associated-data length, crypt length, IV, source, and destination, then call encrypt or decrypt. Decrypt callers must treat `-EBADMSG` as authentication failure.

## Dependencies
Direct includes are `linux/atomic.h`, `linux/container_of.h`, `linux/crypto.h`, `linux/slab.h`, `linux/types.h`.

## Integration Points
Crypto API AEAD algorithms, IPsec special variants, scatterlist users, and synchronous wrapper users.

## Risks
Source/destination layout is a strict associated-data plus text/tag contract. Miscomputed associated-data, tag size, IV duplication for IPsec variants, or zero-length SG entries can cause authentication failures or memory overwrites.

## Test/Build Signals
AEAD crypto selftests, IPsec tests, in-place/out-of-place encryption tests, and bad-tag decrypt tests are the key signals.
