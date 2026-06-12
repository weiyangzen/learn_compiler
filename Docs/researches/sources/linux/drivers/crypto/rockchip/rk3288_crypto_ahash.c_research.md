# Research: sources/linux/drivers/crypto/rockchip/rk3288_crypto_ahash.c

## Purpose
Implements the Rockchip hash accelerator path for SHA1, SHA256, and MD5, using the crypto engine for one-shot digest requests while delegating multipart/update-style operations and alignment-unfriendly requests to software fallback transforms.

## Important APIs/Data Structures
- Fallback/validation helpers:
  - `rk_ahash_need_fallback()`
  - `rk_ahash_digest_fb()`
  - `zero_message_process()`
- Hardware path helpers:
  - `rk_ahash_reg_init()`
  - `crypto_ahash_dma_start()`
  - `rk_hash_prepare()`
  - `rk_hash_unprepare()`
  - `rk_hash_run()`
- Transform lifecycle:
  - `rk_hash_init_tfm()`
  - `rk_hash_exit_tfm()`
- Exported algorithm descriptors:
  - `rk_ahash_sha1`
  - `rk_ahash_sha256`
  - `rk_ahash_md5`

## Control Flow
- The algorithm’s `digest()` entry point checks alignment requirements with `rk_ahash_need_fallback()`; unaligned SG offsets or lengths route immediately to `rk_ahash_digest_fb()`.
- Zero-length digests are synthesized from fixed known hashes because the hardware cannot process an empty message.
- Hardware-bound requests select a device via `get_rk_crypto()` and transfer the request into that device’s crypto engine.
- `rk_hash_run()` resumes runtime PM, DMA-maps the entire SG list, selects hash mode by digest size, initializes registers, then iterates SG-by-SG:
  - start DMA for each SG chunk;
  - wait on the device completion set by the shared IRQ handler;
  - abort on timeout/error.
- After the final DMA chunk, the code polls `RK_CRYPTO_HASH_STS` until hashing completes and then reads digest words directly from `RK_CRYPTO_HASH_DOUT_*`.
- Multipart `init/update/final/finup/import/export` methods simply mirror requests into the fallback ahash transform.

## Dependencies
- Uses runtime PM, DMA mapping, crypto engine, Linux ahash internals, zero-message hash constants, and the shared Rockchip device core from `rk3288_crypto.c`.
- Requires a fallback ahash transform per algorithm instance.

## Integration Points
- Registered by `rk3288_crypto.c` through the `rk_crypto_tmp` descriptors defined here.
- Depends on the shared IRQ handler to complete each DMA step and set `dev->status`.
- Cooperates with debugfs stats through the `stat_req` and `stat_fb` counters in `rk_crypto_tmp`.

## Risks
- Only `digest()` uses hardware; all multipart operations are software fallback, which is simpler but means algorithm behavior/performance diverges sharply by API usage.
- `rk_hash_run()` calls `rk_hash_unprepare()` unconditionally at exit even when `rk_hash_prepare()` failed, which assumes unmapping an unprepared request is harmless.
- Timeout handling reports `-EFAULT` on DMA stalls, which is coarse and may obscure root cause.

## Test/Build Signals
- Build/runtime signal is successful registration of `rk-sha1`, `rk-sha256`, and `rk-md5`.
- Important behavioral tests include zero-length digests, fallback on unaligned SGs, and hardware digest correctness across multi-SG one-shot requests.
