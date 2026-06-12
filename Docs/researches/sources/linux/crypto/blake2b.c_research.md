# Research: sources/linux/crypto/blake2b.c

## Purpose
Registers Crypto API `shash` wrappers for BLAKE2b at 160/256/384/512-bit output sizes, exposing the generic library implementation as keyed or unkeyed synchronous hash algorithms.

## Important APIs/Data Structures
- `struct blake2b_tfm_ctx`: stores optional key material and key length.
- `crypto_blake2b_setkey()`, `crypto_blake2b_init()`, `crypto_blake2b_update()`, `crypto_blake2b_final()`, `crypto_blake2b_digest()`.
- `BLAKE2B_ALG(...)` macro: instantiates four `struct shash_alg` registrations.

## Control Flow
The module defines one algorithm array entry per digest size. `setkey()` copies a caller-provided key into the tfm context after checking the BLAKE2b maximum key size. `init()` reads the configured digest size from the active tfm and initializes the per-request `blake2b_ctx` with `blake2b_init_key()`. Incremental hashing is then plain library delegation through `blake2b_update()` and `blake2b_final()`.

The one-shot `digest()` path bypasses request-state accumulation and calls `blake2b()` directly using the saved optional key and the tfm’s digest size. Module init/uninit bulk-register and bulk-unregister the algorithm array.

## Dependencies
- `crypto/blake2b.h` library routines and state structures.
- Crypto API `shash` registration internals.

## Integration Points
- Exposes names like `blake2b-256` and driver names like `blake2b-256-lib`.
- Consumers can request keyed MAC-like operation via `CRYPTO_ALG_OPTIONAL_KEY`.

## Risks
- `setkey()` copies new key bytes but does not explicitly clear old trailing bytes if a shorter key replaces a longer one; correctness is preserved by `keylen`, but residual bytes remain in context memory.
- No algorithm-specific self-test logic is here; correctness relies on the shared BLAKE2b library and Crypto API self-test infrastructure elsewhere.

## Test/Build Signals
- Module aliases exist for each public and `-lib` variant.
- Build signal is successful registration of four shash algorithms.
- Runtime failures are mostly invalid key length or registration errors.
