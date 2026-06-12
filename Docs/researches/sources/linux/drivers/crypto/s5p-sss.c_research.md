# Research: sources/linux/drivers/crypto/s5p-sss.c

## Purpose
This file is the combined Samsung S5PV210/Exynos Security SubSystem driver for AES acceleration and, on supported variants, hash acceleration. It binds the platform device, programs feed-control/AES/HASH register blocks, manages DMA-style FIFO movement via SG lists, and registers Linux crypto algorithms for AES ECB/CBC/CTR plus SHA1/MD5/SHA256.

## Important APIs and Data Structures
- `struct samsung_aes_variant`: per-SoC register-offset and clock-name description used by probe.
- `struct s5p_aes_dev`: central device object containing I/O mappings, clocks, IRQ, current AES request state, AES queue/tasklet, and separate HASH queue/tasklet/flags.
- `struct s5p_aes_ctx` and `struct s5p_aes_reqctx`: per-TFM key material and per-request mode bits for AES.
- `struct s5p_hash_ctx` / `struct s5p_hash_reqctx`: hash context and streaming-request state (visible through the hash functions in this file).
- AES request path: `s5p_aes_crypt()`, `s5p_aes_handle_req()`, `s5p_tasklet_cb()`, `s5p_aes_crypt_start()`, `s5p_aes_interrupt()`, `s5p_aes_complete()`.
- Hash request path: `s5p_hash_enqueue()`, `s5p_hash_handle_queue()`, `s5p_hash_tasklet_cb()`, `s5p_hash_prepare_request()`, `s5p_hash_xmit_dma()`, `s5p_hash_finish_req()`.
- Probe/remove: `s5p_aes_probe()` and `s5p_aes_remove()`.

## Control Flow
Probe selects the SoC variant from DT match data, maps the shared register range, optionally extends the range for HASH registers on Exynos, enables clocks, requests the feed-control IRQ, initializes AES and HASH queues/tasklets, and registers skcipher algorithms plus optional ahash algorithms.

AES operations start in wrappers such as `s5p_aes_cbc_encrypt()` and funnel into `s5p_aes_crypt()`. That function validates length constraints, stores mode in `s5p_aes_reqctx`, and enqueues onto the device queue. `s5p_tasklet_cb()` dequeues the next request, installs `dev->req`/`dev->ctx`, and calls `s5p_aes_crypt_start()`. The start function selects ECB/CBC/CTR mode, byte-swap policy, and key size; prepares or copies SGs if segment lengths are not block aligned; configures input/output DMA registers; writes key/IV/counter state; enables completion interrupts; and then relies on `s5p_aes_interrupt()` to advance FIFO/DMA work and eventually call `s5p_aes_complete()`.

HASH operations are separate but share the same device. `s5p_hash_init()` initializes per-request state; `s5p_hash_update()/final()/finup()/digest()` enqueue work; `s5p_hash_handle_queue()` serializes the hash queue; `s5p_hash_prepare_request()` builds SG staging and partial-block handling; `s5p_hash_xmit_dma()` pushes data through hash DMA; and `s5p_hash_finish()` / `s5p_hash_finish_req()` extract the digest and complete the request. Export/import preserve the in-flight hash request context for async state save/restore.

## Dependencies
- Linux crypto skcipher and ahash frameworks.
- Platform/DT matching through `of_device_id` and per-variant offsets.
- SG, DMA-mapping, tasklet, interrupt, clock, and spinlock kernel APIs.
- Optional build-time interaction with `CONFIG_CRYPTO_DEV_EXYNOS_HASH`, which controls whether the hash side is attempted.

## Integration Points
- Publishes skcipher algorithms `ecb(aes)`, `cbc(aes)`, and `ctr(aes)` with driver names `*-s5p`.
- Publishes ahash algorithms `sha1`, `md5`, and `sha256` with driver names `exynos-*` when the mapped hardware region supports HASH.
- Shares one global device pointer `s5p_dev`, so only one instance is supported at a time; `probe` rejects a second instance with `-EEXIST`.
- Integrates with platform clocks named by the matched variant and uses DT-compatible entries from `s5p_sss_dt_match`.

## Risks
- Single-instance global state (`s5p_dev`) is a clear scalability limit and can become fragile if multiple compatible devices ever appear.
- The hash path conditionally rewrites the mapped resource end to expose more registers; if the register layout or DT resource sizing changes, HASH enablement may silently fall back to AES-only mode.
- Unaligned AES SG lengths trigger copied SG lists rather than fallback transforms; correctness depends on copy/unmap cleanup paths staying consistent across IRQ/error handling.
- Hash and AES share feed-control resources. The comments already note register overlap with the PRNG block on some variants, which is an integration hazard.
- The file is very large and multiplexes two acceleration engines plus platform management in one unit, increasing regression risk when changing shared interrupt or queue logic.

## Test and Build Signals
- Build signals: `module_platform_driver(s5p_aes_crypto)` plus DT table `s5p_sss_dt_match` show this is the platform entry for `"s5p-secss"`.
- Registration signals: AES algorithms are always registered; HASH algorithms are registered only when `pdata->use_hash` is enabled after resource mapping succeeds.
- Runtime signals: `dev_info(dev, "s5p-sss driver registered")` marks successful initialization; multiple `dev_dbg()`/`dev_warn()` sites surface alignment fallbacks and unavailable IRQs.
- Error signals: probe returns on missing resources/clocks/IRQ; AES rejects invalid block lengths except CTR; setkey rejects non-128/192/256-bit keys; hash registration unwinds partially-registered algorithms on failure.
