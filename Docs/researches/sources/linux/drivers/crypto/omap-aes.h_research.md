# Research: sources/linux/drivers/crypto/omap-aes.h

## Purpose
Defines the OMAP AES driver’s register layout macros, mode flags, context/request/device structures, and the cross-file function prototypes used by the OMAP AES implementation. It is the contract layer that lets the AES C file bind Linux crypto-engine requests to SoC-specific register offsets and DMA behavior.

## Important APIs/Data Structures
- `struct omap_aes_ctx`: stores AES key material, optional RFC4106 nonce bytes, and a software fallback `crypto_skcipher`.
- `struct omap_aes_gcm_ctx`: extends the base context with `struct aes_enckey` for GCM key scheduling.
- `struct omap_aes_reqctx`: per-request state with mode bits, IV, auth tag buffer, and tail-placed fallback request storage.
- `struct omap_aes_dev`: live hardware instance state, including MMIO base, engine, current request pointers, DMA channels, SG alignment scratch entries, and platform data.
- `struct omap_aes_pdata`: per-SoC register offsets, DMA trigger callback, algorithm tables, and revision bitfield masks.
- Macros such as `AES_REG_KEY()`, `AES_REG_CTRL()`, `AES_REG_MASK()`, `AES_REG_IRQ_STATUS()`, and mode flags like `FLAGS_CBC`, `FLAGS_CTR`, `FLAGS_GCM`, `FLAGS_RFC4106_GCM`.

## Control Flow
- Request handling code in the AES implementation uses `omap_aes_reqctx.mode` plus the `FLAGS_*` bits defined here to decide whether to program ECB/CBC/CTR/GCM hardware paths.
- The implementation resolves hardware register addresses through `struct omap_aes_pdata` and the `AES_REG_*` macros instead of embedding offsets.
- Completion and DMA paths use `struct omap_aes_dev` members defined here to keep the current request, SG state, DMA channels, and copied-buffer bookkeeping coherent across IRQ/workqueue callbacks.

## Dependencies
- Pulls in `<crypto/aes.h>` for AES sizes and `struct aes_enckey`.
- Expects Linux crypto-engine types such as `struct skcipher_engine_alg`, `struct aead_engine_alg`, `struct crypto_engine`, `struct skcipher_request`, and `struct aead_request` from the including C file context.
- Depends on generic Linux kernel DMA, scatterlist, completion, and device types referenced in the structs.

## Integration Points
- Shared with the OMAP AES implementation file and any SoC-specific glue that fills `struct omap_aes_pdata`.
- Declares exported helper functions like `omap_aes_read()`, `omap_aes_write_ctrl()`, `omap_aes_crypt_dma_start()`, and GCM entry points such as `omap_aes_gcm_encrypt()` and `omap_aes_gcm_crypt_req()`.
- Its queue length and autosuspend constants shape how the driver plugs into the crypto engine and PM runtime framework.

## Risks
- The register macros assume `pdata` offsets are correct; a bad table would silently misprogram the engine.
- `struct omap_aes_reqctx` relies on `fallback_req` staying at the end, so future edits can break request-size assumptions.
- Copy/alignment status uses bit shifts shared with cleanup logic; mismatched flag usage in the C file would leak pages or skip copy-back.

## Test/Build Signals
- Header-only file, so build signal is successful inclusion by the AES driver and related algorithm registration code.
- Presence of GCM/RFC4106 prototypes and context fields indicates the implementation is expected to register both skcipher and AEAD variants when enabled.
