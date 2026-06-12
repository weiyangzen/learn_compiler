# Research: sources/linux/drivers/crypto/omap-aes.c

## Purpose
Provides the core OMAP AES hardware driver: probe/remove, DMA/PIO data movement, crypto-engine queueing, fallback routing, skcipher registration, and platform-data selection for OMAP2/3/4 variants. It also hosts the AEAD registration table that points GCM work into `omap-aes-gcm.c`.

## Important APIs/Data Structures
- Device/runtime helpers: `omap_aes_hw_init()`, `omap_aes_write_ctrl()`, `omap_aes_dma_init()`, `omap_aes_crypt_dma_start()`, `omap_aes_done_task()`.
- Request path: `omap_aes_prepare_req()`, `omap_aes_crypt_req()`, `omap_aes_crypt()`.
- Fallback controls: global `aes_fallback_sz`, `omap_aes_setkey()`, and fallback transform allocation in `omap_aes_init_tfm()`.
- Registration tables: `algs_ecb_cbc[]`, `algs_ctr[]`, `algs_aead_gcm[]`, `omap_aes_pdata_*`.
- Probe/remove: `omap_aes_probe()` / `omap_aes_remove()`.

## Control Flow
- Probe allocates device state, maps MMIO resources, enables runtime PM, initializes DMA or IRQ-driven PIO fallback, links the device into a global round-robin list, starts the crypto engine, and registers skcipher plus optional AEAD algorithms from platform data.
- Small skcipher requests below `aes_fallback_sz` use the software fallback immediately; larger ones are queued on the crypto engine.
- Engine callbacks prepare aligned scatterlists, write key/IV/control registers, DMA or PIO the data, then complete requests in `omap_aes_done_task()`.
- OMAP4 platform data also advertises AEAD GCM algorithms, whose per-request execution lives in `omap-aes-gcm.c`.

## Dependencies
- `omap-crypto.h`, `omap-aes.h`, DMAengine, PM runtime, crypto engine, and OF/platform resource helpers.
- Shares AEAD entry points with `omap-aes-gcm.c`.

## Integration Points
- Registers `ecb(aes)`, `cbc(aes)`, `ctr(aes)`, `gcm(aes)`, and `rfc4106(gcm(aes))` depending on platform data.
- Exposes sysfs knobs `queue_len` and `fallback` for runtime tuning.
- OF matches `ti,omap2-aes`, `ti,omap3-aes`, and `ti,omap4-aes`.

## Risks
- Remove path unconditionally dereferences `dd->pdata->aead_algs_info`, which is notable because OMAP2/3 platform data do not populate AEAD info; that cleanup path deserves scrutiny.
- DMA/PIO dual-mode support and scatterlist alignment logic make request cleanup easy to regress.
- `omap_aes_setkey()` ignores fallback setkey errors and still returns success, which may mask software-fallback misconfiguration.

## Test/Build Signals
- Built as platform driver `omap-aes` with `module_platform_driver`.
- Strong runtime signals are successful probe, crypto engine startup, algorithm registration, sysfs group creation, and working DMA or IRQ-driven PIO transfers.
- Variant-specific build/runtime coverage should include at least one OMAP4 path because that is where AEAD GCM registration is enabled.
