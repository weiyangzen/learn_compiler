# Research: sources/linux/include/linux/crypto.h

## Purpose
This header defines common kernel Crypto API types, flags, algorithm descriptors, transform objects, asynchronous request handling, and helper accessors.

## Important APIs/data structures
It defines algorithm type and flag macros, transform request flags, `CRYPTO_MAX_ALG_NAME`, alignment helpers, `crypto_completion_t`, `struct crypto_async_request`, `struct cipher_alg`, `struct crypto_alg`, `struct crypto_wait`, and `struct crypto_tfm`. APIs include `crypto_req_done()`, `crypto_wait_req()`, `crypto_init_wait()`, `crypto_has_alg()`, `crypto_alloc_base()`, `crypto_destroy_tfm()`, transform property accessors, request callback setup, request cloning, and stack request initialization.

## Control flow
Providers register algorithms described by `struct crypto_alg`. Users allocate transforms by algorithm name/type/mask, configure request callbacks, submit synchronous or asynchronous operations through type-specific APIs, and use `crypto_wait_req()` to wait for `-EINPROGRESS` or `-EBUSY` completions. Transform helpers read algorithm metadata and manage request flags.

## Dependencies
It includes completion, errno, refcount types, slab, and generic types. It forward-declares crypto type and module structures.

## Integration points
This is a base header for the kernel crypto subsystem, symmetric ciphers, hash/aead/skcipher wrappers, hardware crypto drivers, module autoloading, FIPS policy, and users that allocate crypto transforms.

## Risks
Flags encode security and allocation constraints; wrong masks can select inappropriate algorithms. Alignment and memory-allocation flags matter in atomic or DMA-sensitive contexts. Stack requests must preserve `CRYPTO_TFM_REQ_ON_STACK` semantics. Async wait users must initialize completions correctly.

## Test/build signals
Crypto self-tests, algorithm registration tests, async completion tests, FIPS/internal algorithm policy tests, and hardware fallback coverage are key. Build coverage includes generic and hardware crypto providers.
