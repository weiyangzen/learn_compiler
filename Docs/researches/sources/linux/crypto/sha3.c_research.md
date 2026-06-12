# Research: sources/linux/crypto/sha3.c

## Purpose
Registers SHA3-224, SHA3-256, SHA3-384, and SHA3-512 as shash algorithms backed by the shared SHA-3 library implementation. The wrapper is intentionally thin because the underlying library already handles the sponge state and absorb/final logic.

## Important APIs/data structures
The macro `SHA3_CTX(desc)` casts a shash descriptor to `struct sha3_ctx`. Variant-specific init callbacks select the digest capacity, `crypto_sha3_update()` and `crypto_sha3_final()` forward to the shared sponge routines, `crypto_sha3_*_digest()` provide one-shot helpers, and `crypto_sha3_export_core()` / `crypto_sha3_import_core()` serialize the raw SHA-3 context buffer.

## Control flow
Each transform initializes the correct SHA-3 variant, absorbs message bytes through `sha3_update()`, and squeezes the digest with `sha3_final()`. One-shot digest callbacks call the fully combined library helpers directly. Module init registers the four shash descriptors and module exit unregisters them.

## Dependencies
Depends on the shared SHA-3 library in `<crypto/sha3.h>` and the internal hash registration API. There is no HMAC support in this file, and unlike SHA-1/SHA-2 wrappers it only exports the core state without extra partial-count trailer logic because the SHA-3 context format is already suitable for the intended shash operations.

## Integration points
This file is the direct Crypto API wrapper over the SHA-3 library, giving callers named algorithms and library aliases for the four digest sizes. It is also the source of the `sha3-*-lib` identifiers that other kernel code can request explicitly.

## Risks
The wrapper is simple, so the main risk is drift between the shash descriptor metadata and the underlying library context size or digest size. Because it omits HMAC variants, callers needing keyed SHA-3 constructions must look elsewhere. Export/import users also depend on the raw `sha3_ctx` layout staying stable.

## Test/build signals
Build success is successful registration of all four variants. Runtime validation should cover published SHA-3 vectors for each digest size, one-shot and incremental usage, and core export/import round trips for partially absorbed states.
