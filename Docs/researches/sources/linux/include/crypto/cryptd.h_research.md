# Research: sources/linux/include/crypto/cryptd.h

## Purpose
Declares the cryptd AEAD wrapper used to queue crypto work to kernel worker context.

## Important APIs/Data Structures
Important macros/constants include `_CRYPTO_CRYPT_H`. Important data structures/types include `cryptd_aead`, `crypto_aead`. Important callable APIs include `__cryptd_aead_cast`, `cryptd_alloc_aead`, `cryptd_aead_child`, `cryptd_aead_queued`, `cryptd_free_aead`.

## Control Flow
Callers allocate a cryptd AEAD wrapper, retrieve the child AEAD when needed, test queued status, and free the wrapper when done.

## Dependencies
Direct includes are `linux/types.h`, `crypto/aead.h`.

## Integration Points
Crypto users that need asynchronous offload wrappers around synchronous or SIMD-sensitive algorithms.

## Risks
Queued work changes execution context and lifetime rules. Freeing while requests are pending or using the child after wrapper teardown is unsafe.

## Test/Build Signals
Async crypto selftests and module unload with pending-work coverage are the useful signals.
