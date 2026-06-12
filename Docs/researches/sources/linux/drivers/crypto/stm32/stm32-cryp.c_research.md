# Research: sources/linux/drivers/crypto/stm32/stm32-cryp.c

## Purpose
This file implements the STM32 CRYP hardware accelerator driver for block ciphers and AEAD modes. It exposes asynchronous Linux crypto API algorithms for AES, DES, and 3DES block modes plus AES-GCM and AES-CCM, routing requests through a `crypto_engine` worker and then through either DMA or interrupt-driven PIO handling depending on hardware capability and scatterlist alignment.

## Important APIs/Data Structures
- `struct stm32_cryp_caps`: SoC capability table describing register layout and feature toggles such as AEAD support, key programming style, IV protection, padding workaround needs, and register offsets.
- `struct stm32_cryp_ctx`: per-transform state holding the bound device pointer, key length, programmed key words, and transform flags.
- `struct stm32_cryp_reqctx`: per-request state; currently carries the selected mode flags.
- `struct stm32_cryp`: device instance containing MMIO base, clock, engine, request pointers, DMA channels, SG bookkeeping, scatter walks, and mode-dependent state like `authsize`, `payload_in`, and `last_ctr`.
- `stm32_cryp_crypt()` / `stm32_cryp_aead_crypt()`: front-door request submission helpers that find a device, record mode bits in the request context, and submit to the crypto engine.
- `stm32_cryp_prepare_req()`: central request shaper that interprets cipher vs AEAD lengths, initializes mode flags, preps SG traversal, chooses DMA vs interrupt mode, and runs hardware initialization.
- `stm32_cryp_cipher_one_req()` / `stm32_cryp_aead_one_req()`: engine callbacks that prepare the request and start either DMA, header DMA, or interrupt processing.
- `stm32_cryp_dma_start()` / `stm32_cryp_it_start()`: execution backends.
- `crypto_algs[]` and `aead_algs[]`: algorithm registration tables for skcipher and AEAD instances.
- `stm32_cryp_probe()` / `stm32_cryp_remove()`: platform-driver lifecycle with DMA, PM, engine, and algorithm registration handling.

## Control Flow
During probe, the driver matches a compatible string to a capability table, maps MMIO registers, requests the IRQ pair, enables the clock, configures runtime PM, optionally pulses reset, initializes DMA channels, adds the device to a global list, starts a `crypto_engine`, and registers skcipher algorithms plus AEAD algorithms when the selected SoC supports them.

At transform use time, `setkey` functions validate keys and copy them into `struct stm32_cryp_ctx`. Encrypt/decrypt entry points first check request invariants such as block-size alignment for ECB/CBC or valid CCM IV/authsize constraints, then call `stm32_cryp_crypt()` or `stm32_cryp_aead_crypt()` with a mode bitmask like `FLG_AES | FLG_CBC | FLG_ENCRYPT`.

The engine callback path starts in `stm32_cryp_prepare_req()`. It binds `cryp->ctx`, derives `hw_blocksize`, computes payload and associated-data lengths, stores request pointers, and runs either `stm32_cryp_cipher_prepare()` or `stm32_cryp_aead_prepare()` to choose DMA strategy. DMA is used only when the hardware is AES-capable, DMA channels exist, SG entries are word-aligned, and block alignment plus CTR-overflow constraints are satisfied. Otherwise the driver falls back to interrupt-driven scatterwalk I/O.

After SG preparation, `stm32_cryp_hw_init()` programs keys, IVs, mode configuration, and special GCM/CCM header state. Request execution then proceeds by one of three paths: `stm32_cryp_header_dma_start()` for AEAD headers, `stm32_cryp_dma_start()` for DMA payload transfer, or `stm32_cryp_it_start()` which enables interrupts and lets the IRQ handlers stream blocks through helper routines such as `stm32_cryp_irq_write_data()`, `stm32_cryp_irq_read_data()`, `stm32_cryp_irq_write_gcmccm_header()`, and padding-specific handlers. Completion eventually funnels through `stm32_cryp_finish_req()`, which finalizes the crypto-engine request and releases request-owned resources.

## Dependencies
- Linux crypto engine API for serialized async request execution and algorithm registration.
- Linux `skcipher` and `aead` internal APIs for transform setup and request submission.
- DMA engine API for slave configuration, SG DMA prep, and completion callbacks.
- Scatterlist/scatterwalk helpers for both DMA and interrupt-driven streaming.
- Clock, reset, runtime PM, OF match, platform-driver, and threaded IRQ infrastructure.
- DES key-verification helpers and AES constants from the kernel crypto headers.

## Integration Points
- Registers skcipher driver names including `stm32-ecb-aes`, `stm32-cbc-aes`, `stm32-ctr-aes`, `stm32-ecb-des`, `stm32-cbc-des`, `stm32-ecb-des3`, and `stm32-cbc-des3`.
- Registers AEAD driver names `stm32-gcm-aes` and `stm32-ccm-aes` on SoCs whose `caps->aeads_support` is true.
- Uses global device-list selection via `stm32_cryp_find_dev()` so transform contexts can bind to the first available hardware instance.
- Integrates with runtime PM for autosuspend and with DT compatibles `stericsson,ux500-cryp`, `st,stm32f756-cryp`, and `st,stm32mp1-cryp`.
- Encodes SoC differences in `ux500_data`, `f7_data`, and `mp1_data`, especially around register layout and workarounds.

## Risks
- Request preparation and execution are heavily mode-dependent; subtle SG alignment or partial-block corner cases can switch between DMA and PIO paths with different behavior.
- CTR mode explicitly disables some DMA truncation cases and checks for counter overflow, which means large or oddly aligned requests can silently lose DMA acceleration.
- AEAD handling is complex: header DMA, payload DMA, interrupt fallback, tag readback, and GCM/CCM-specific padding/header logic all have separate code paths.
- The driver stores a device pointer in the transform context and also re-finds devices from a global list; multi-device distribution is basic and may not balance load.
- Error recovery mostly finishes the request with an error; mid-flight hardware cleanup relies on the completion path behaving correctly.

## Test/Build Signals
- Build is enabled by `CONFIG_CRYPTO_DEV_STM32_CRYP` and the local Makefile target.
- Probe-time success signals include clock enable, IRQ request, DMA channel setup, engine start, and algorithm registration.
- Runtime tests should cover AES ECB/CBC/CTR, DES/3DES ECB/CBC, GCM/CCM encrypt/decrypt, DMA and non-DMA transfers, CTR near-overflow conditions, and short/unusual SG layouts that force fallback paths.
- Device-tree coverage matters because capability tables alter supported features and register offsets substantially across Ux500, STM32F7, and STM32MP1.
