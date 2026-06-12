# Research: sources/linux/crypto/drbg.c

## Purpose
`drbg.c` implements the kernel’s NIST SP800-90A deterministic random bit generators for CTR, Hash, and HMAC constructions, each in prediction-resistant and non-prediction-resistant variants, and exposes them through the `crypto_rng` API.

## Important APIs and Data Structures
The file revolves around `struct drbg_state`, `struct drbg_core`, and `struct drbg_state_ops`. `drbg_cores[]` describes the supported constructions and the backend primitive names. `drbg_state_ops` supplies construction-specific `update()` and `generate()` callbacks plus backend init/fini hooks.

Common lifecycle entry points are `drbg_instantiate()`, `drbg_seed()`, `drbg_generate()`, `drbg_generate_long()`, and `drbg_uninstantiate()`.

Kernel-crypto glue is provided by `drbg_kcapi_init()`, `drbg_kcapi_cleanup()`, `drbg_kcapi_seed()`, `drbg_kcapi_random()`, and `drbg_kcapi_set_entropy()`.

Backend adapters include hash/HMAC helpers (`drbg_init_hash_kernel()`, `drbg_kcapi_hash()`, `drbg_kcapi_hmacsetkey()`) and CTR helpers (`drbg_init_sym_kernel()`, `drbg_kcapi_sym_ctr()`).

## Control Flow
Instantiation begins in `drbg_kcapi_seed()`, which maps the RNG driver name like `drbg_pr_ctr_aes256` or `drbg_nopr_sha256` back to a `drbg_core` entry and prediction-resistance flag via `drbg_convert_tfm_core()`, then calls `drbg_instantiate()`.

`drbg_instantiate()` allocates construction-specific state on first use with `drbg_alloc_state()`, optionally prepares a Jitter RNG for extra entropy in FIPS mode, and seeds the DRBG through `drbg_seed()`.

`drbg_seed()` gathers entropy from `get_random_bytes()` and optionally from `jitterentropy_rng`, attaches personalization/additional input when provided, initializes state buffers `V` and `C` on first seed, then delegates the SP800-90A update logic to `__drbg_seed()`. `__drbg_seed()` updates state, records `last_seed_time`, resets `reseed_ctr`, and sets the reseed threshold according to whether the seed source is partial or fully initialized.

Random generation enters through `drbg_kcapi_random()` and `drbg_generate_long()`. The long wrapper splits oversized requests into standard-compliant chunks. Each chunk locks `drbg_mutex` and calls `drbg_generate()`, which enforces max request size and max additional-input size, reseeds when prediction resistance is requested or the reseed counter/time threshold is exceeded, then invokes the construction-specific `generate()` function and increments `reseed_ctr`.

Cleanup paths call `drbg_uninstantiate()`, which frees the optional Jitter RNG, tears down backend crypto handles, and scrubs/frees state buffers.

Module init runs `drbg_healthcheck_sanity()` in FIPS mode, fills `drbg_algs[]` with both PR and non-PR variants of every core, and registers them with `crypto_register_rngs()`.

## Dependencies
The file depends on `crypto/drbg.h`, `crypto/df_sp80090a.h`, synchronous hash APIs, skcipher APIs for CTR mode, kernel RNG infrastructure (`get_random_bytes()`, `rng_is_initialized()`), optional `jitterentropy_rng`, and FIPS helpers including the continuous test logic.

The CTR construction depends on `df_sp80090a.c` for the derivation function and allocates an internal `ctr(<backend>)` skcipher.

## Integration Points
This file is the kernel’s standards-oriented RNG layer. Callers access it through the generic `crypto_rng` interface using names like `stdrng`, `drbg_pr_*`, and `drbg_nopr_*`.

The constructions are selected by crypto driver name rather than separate modules, so registration priority matters. In FIPS mode the file boosts its own priorities to bias `stdrng` selection toward these DRBGs.

Test harnesses can inject deterministic entropy with `set_ent`, which fills `drbg->test_data`.

## Risks
This is one of the more stateful files in the crypto tree. It mixes entropy collection, standards logic, mutex-protected mutable state, multiple backend types, optional FIPS behavior, and chunked request processing.

Behavior differs materially across FIPS/non-FIPS, PR/non-PR, and CTR/Hash/HMAC backends. A change that is safe for one construction can violate another construction’s state-size or reseed assumptions.

The code relies on careful buffer sizing for `V`, `C`, scratchpads, CTR outscratch space, and optional previous-output buffers for continuous tests. Those allocations are derived from security-strength and backend block-size formulas, so regressions here are high risk.

The file intentionally compresses many backend failures into standard errno values. Diagnosing entropy-source or backend-instantiation issues often requires reading the debug/info logs.

## Test/Build Signals
Build/runtime signals include successful FIPS sanity-check completion, successful registration of `ARRAY_SIZE(drbg_cores) * 2` RNG algorithms, and module aliases for `stdrng`.

Good functional signals are: successful instantiate/seed/generate cycles for PR and non-PR names, correct chunking of oversized requests through `drbg_generate_long()`, reseed behavior when thresholds expire, and successful backend allocation for hash/HMAC/CTR variants.
