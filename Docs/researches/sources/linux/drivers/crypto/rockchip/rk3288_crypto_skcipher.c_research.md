# Research: sources/linux/drivers/crypto/rockchip/rk3288_crypto_skcipher.c

## Purpose
This file implements the RK3288 symmetric-cipher offload path for the Rockchip crypto driver. It exposes asynchronous Linux crypto `skcipher` algorithms for AES, DES, and 3DES in ECB/CBC modes, decides when requests are safe for hardware processing, and falls back to software when scatterlists, alignment, or block sizing do not match the engine’s restrictions.

## Important APIs and Data Structures
- `rk_cipher_need_fallback()`: validates request shape before offload. It rejects zero-length requests, non-32-bit-aligned scatterlist offsets, segment lengths that are not block-size multiples, and source/destination segment mismatches.
- `rk_cipher_fallback()`: rebinds the request to the per-TFM fallback transform and invokes software encrypt/decrypt.
- `rk_cipher_handle_req()`: obtains the shared `rk_crypto_info` device state and submits eligible requests to the `crypto_engine`.
- `rk_cipher_run()`: main engine callback that resumes runtime PM, maps SGs for DMA, programs keys/IV/mode registers, starts DMA, waits for completion, updates IV chaining state, and finalizes the async request.
- `rk_cipher_hw_init()`: writes DES/AES mode bits, key material, FIFO byte-swap configuration, and interrupt enables into hardware registers.
- `rk_cipher_ctx`: per-transform key/fallback container from `rk3288_crypto.h`.
- `rk_cipher_rctx`: per-request state carrying mode bits, device pointer, fallback request storage, and IV backup.
- `rk_crypto_tmp`: algorithm wrapper used here to publish stats counters and algorithm descriptors.

## Control Flow
Users enter through mode-specific wrappers such as `rk_aes_cbc_encrypt()` or `rk_des3_ede_ecb_decrypt()`, which set request mode bits in `rk_cipher_rctx` and call `rk_cipher_handle_req()`. If request layout is unsupported, the file routes directly to `rk_cipher_fallback()`. Otherwise it queues the request on the Rockchip crypto engine.

`rk_cipher_run()` is the worker entrypoint. It powers the device with `pm_runtime_resume_and_get()`, preserves the next IV for decrypt chaining, DMA-maps source and destination SG entries one pair at a time, calls `rk_cipher_hw_init()`, writes the current IV, starts block DMA, waits up to two seconds for completion, unmaps DMA, and rolls IV state forward. After the full crypt length is consumed it writes back the final IV expected by the crypto API and finalizes through `crypto_finalize_skcipher_request()`.

TFM lifetime is handled by `rk_cipher_tfm_init()` and `rk_cipher_tfm_exit()`, which allocate/free a same-name software fallback and size request contexts large enough to embed the fallback request.

## Dependencies
- Linux crypto engine framework: `crypto_transfer_skcipher_request_to_engine()`, `crypto_finalize_skcipher_request()`.
- Linux skcipher and scatterwalk APIs.
- DMA mapping API for per-segment map/unmap.
- Runtime PM via `pm_runtime_resume_and_get()` and `pm_runtime_put_autosuspend()`.
- Rockchip register definitions and shared device structures from `rk3288_crypto.h`.

## Integration Points
- Registers six async skcipher algorithms through exported `rk_crypto_tmp` descriptors: `ecb(aes)`, `cbc(aes)`, `ecb(des)`, `cbc(des)`, `ecb(des3_ede)`, and `cbc(des3_ede)`.
- Relies on the broader Rockchip driver to provide `get_rk_crypto()`, IRQ/DMA completion signaling, register macros like `CRYPTO_WRITE`, and the `crypto_engine` instance.
- Uses software fallback transforms with the same algorithm names so callers see standard Linux crypto semantics even when hardware cannot handle a request.

## Risks
- The hardware path operates SG entry by SG entry and assumes source/destination traversal stays in lockstep; malformed or unusual SG layouts are kicked to fallback, but any missed layout corner case could corrupt IV progression.
- Timeout handling logs `DMA timeout` and returns an error after waiting on completion, but there is no local hardware reset in this file; recovery depends on outer driver logic.
- Fallback statistics and request statistics are maintained inside algorithm templates, so concurrent accounting correctness depends on surrounding assumptions about access patterns.
- DES/3DES support is still exposed here, which may be undesirable in hardened configurations even if the kernel crypto layer permits it.

## Test and Build Signals
- Build signals: this file is clearly intended to compile as part of the Rockchip crypto driver and depends on `rk3288_crypto.h` definitions plus the crypto engine framework.
- Registration signals: each algorithm descriptor sets driver name, priority `300`, async/fallback flags, block size, key limits, and `do_one_request = rk_cipher_run`.
- Runtime signals: fallback counters (`stat_fb`, `stat_fb_align`, `stat_fb_len`, `stat_fb_sgdiff`) and request counters (`stat_req`) provide operational visibility.
- Error signals: invalid key sizes return `-EINVAL`; DMA mapping failures return `-EINVAL`; DMA timeout returns `-EFAULT`.
