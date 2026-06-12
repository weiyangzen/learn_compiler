# Research: sources/linux/crypto/xxhash_generic.c

## Purpose
This file wraps the kernel’s `lib/xxhash` implementation in a Crypto API `shash` algorithm, exposing seeded `xxhash64` hashing as a synchronous digest primitive.

## Important APIs/data structures
- `struct xxhash64_tfm_ctx`: stores the optional 64-bit seed.
- `struct xxhash64_desc_ctx`: contains `struct xxh64_state` for incremental hashing.
- `xxhash64_setkey()`: interprets the optional key as the 64-bit seed.
- `xxhash64_init()`, `xxhash64_update()`, `xxhash64_final()`, `xxhash64_digest()`.
- `static struct shash_alg alg`.

## Control flow
If a key is provided, `xxhash64_setkey()` requires it to be exactly 8 bytes and stores it as a little-endian seed. `xxhash64_init()` resets the per-request `xxh64_state` with that seed. `update()` streams bytes into the library implementation, `final()` emits the 64-bit digest in little-endian form, and `digest()` provides the one-shot fast path by directly calling `xxh64()`. Module init registers the shash algorithm; module exit unregisters it.

## Dependencies
- Crypto shash interfaces from `<crypto/internal/hash.h>`.
- Core hashing routines from `<linux/xxhash.h>`.
- Unaligned little-endian load/store helpers.

## Integration points
- Advertises algorithm names `"xxhash64"` and `"xxhash64-generic"`.
- Marks the key as optional via `CRYPTO_ALG_OPTIONAL_KEY`, mapping naturally onto xxHash’s seed concept.
- Bridges a non-cryptographic hash library into the Crypto API namespace.

## Risks
- Despite living under the Crypto API, xxHash is not a cryptographic hash; callers must not infer collision or adversarial-strength properties from the interface alone.
- The seed format is fixed to 8 bytes little-endian, so cross-platform expectations must match that representation.
- No truncation or variant handling exists here beyond the fixed 64-bit digest.

## Test/build signals
- The implementation is very small and mostly delegates to `lib/xxhash`.
- `setkey()` has a single explicit validation path returning `-EINVAL` on wrong seed length.
- Registration metadata sets block size to 32 bytes, matching xxHash64’s internal chunk size.
