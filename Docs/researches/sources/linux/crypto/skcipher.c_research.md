# Research: sources/linux/crypto/skcipher.c

## Purpose
`skcipher.c` is the core implementation of the Linux symmetric-key cipher (`skcipher`) frontend. It provides scatterlist walking, key setup, import/export plumbing, transform initialization, algorithm registration, and a simple-instance constructor for block-cipher modes built on `crypto_cipher`.

## Important APIs And Data Structures
- `struct skcipher_walk`: the core scatterwalk state machine used by skcipher and AEAD implementations that process data incrementally.
- Walk helpers: `skcipher_walk_virt()`, `skcipher_walk_aead_encrypt()`, `skcipher_walk_aead_decrypt()`, `skcipher_walk_done()`.
- Transform operations: `crypto_skcipher_setkey()`, `crypto_skcipher_encrypt()`, `crypto_skcipher_decrypt()`, `crypto_skcipher_export()`, `crypto_skcipher_import()`.
- Registration and lookup APIs: `crypto_alloc_skcipher()`, `crypto_alloc_sync_skcipher()`, `crypto_register_skcipher()`, `crypto_register_skciphers()`, `skcipher_register_instance()`, `crypto_grab_skcipher()`.
- Preparation helpers: `skcipher_prepare_alg_common()` and the file-local `skcipher_prepare_alg()`.
- Simple-mode support: `skcipher_alloc_instance_simple()`, `skcipher_setkey_simple()`, `skcipher_init_tfm_simple()`, `skcipher_exit_tfm_simple()`.
- `crypto_skcipher_type`: the `struct crypto_type` descriptor for this frontend.

## Control Flow
Data-path control flow starts with the walk engine. `skcipher_walk_virt()` or the AEAD-specific variants initialize `struct skcipher_walk` from the request scatterlists, IV, block size, alignment mask, and either `walksize` or `chunksize`. `skcipher_walk_next()` then chooses one of three processing modes for each step: a fast mapped path when source and destination are suitably aligned, a copy path using a temporary page when alignment is wrong, or a slow path that assembles a block-sized bounce buffer when scatterlist fragments are too short. `skcipher_walk_done()` advances scatterwalk state, copies buffered output back when needed, propagates IV updates, frees temporary memory, and optionally schedules between pages when sleeping is allowed.

Key setup flows through `crypto_skcipher_setkey()`. Native `skcipher` algorithms are validated against min/max key sizes and, if needed, get an aligned key copy before invoking the driver’s `setkey`. Legacy-backed algorithms whose `cra_type` is not `crypto_skcipher_type` are redirected to `crypto_lskcipher_setkey()`. Any failure restores `CRYPTO_TFM_NEED_KEY`; success clears it.

Encryption and decryption are thin dispatchers. `crypto_skcipher_encrypt()` and `crypto_skcipher_decrypt()` first reject missing-key use with `-ENOKEY`, then either call the native algorithm or route through legacy scatterlist adapters (`crypto_lskcipher_encrypt_sg()` / `decrypt_sg()`).

Registration goes through `skcipher_prepare_alg_common()` and `skcipher_prepare_alg()`. These routines enforce size limits on IV/chunk/state/walk buffers, default `chunksize` and `walksize` when omitted, require import/export support when `statesize` is nonzero, and stamp the base algorithm as `CRYPTO_ALG_TYPE_SKCIPHER`. `crypto_register_skcipher()` and related multi-register helpers publish the prepared algorithms.

The file also owns transform initialization. `crypto_skcipher_init_tfm()` sets `CRYPTO_TFM_NEED_KEY` for keyed transforms, sizes request contexts differently for native and legacy-backed implementations, installs an exit hook when present, and delegates to the algorithm’s `init` callback. `crypto_alloc_sync_skcipher()` adds an extra safety check that request sizes fit the on-stack synchronous request budget.

## Dependencies
- Internal cipher/AEAD/skcipher APIs from `crypto/internal/*.h`.
- Scatterwalk and memory-management helpers for page mapping, bounce buffers, and sleep-vs-atomic allocations.
- `"skcipher.h"` for local legacy-wrapper helpers and common preparation declarations.
- Crypto user/procfs reporting infrastructure via `cryptouser.h`, netlink, and `seq_file`.

## Integration Points
- Concrete skcipher drivers register their `struct skcipher_alg` through this file.
- AEAD implementations reuse `skcipher_walk` helpers for bulk payload traversal after associated data.
- Templates for simple block-cipher modes can use `skcipher_alloc_instance_simple()` to build instances around a spawned `crypto_cipher`.
- Legacy skcipher implementations are still supported through the `crypto_lskcipher_*` bridge declared in the local header.

## Risks
- The walk engine is stateful and subtle: alignment flags, source/destination aliasing, and `res` semantics in `skcipher_walk_done()` must match algorithm behavior exactly or pages/buffers are advanced incorrectly.
- Import/export requirements depend on `statesize`. An algorithm that claims state but omits one callback is rejected, while a zero-state algorithm gets no-op import/export automatically.
- `crypto_alloc_sync_skcipher()` assumes request sizes above `MAX_SYNC_SKCIPHER_REQSIZE` are unsafe for on-stack use and hard-fails; algorithm changes that increase reqsize can silently break sync allocations.
- Legacy-wrapper and native paths have different request-context layouts, so callers or templates that make assumptions about `skcipher_request_ctx()` can easily break.

## Test/Build Signals
- Build signals: registration validates size bounds against `PAGE_SIZE`; failures return `-EINVAL`.
- Runtime signals: `-ENOKEY`, key-size `-EINVAL`, and allocation failures in bounce-buffer paths are expected failure modes to test.
- Coverage should exercise aligned and unaligned scatterlists, in-place and out-of-place requests, AEAD payload walking, import/export round trips, simple-instance construction, and sync allocation reqsize checks.
