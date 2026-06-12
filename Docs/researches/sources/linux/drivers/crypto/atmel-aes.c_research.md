# Research: sources/linux/drivers/crypto/atmel-aes.c

## Purpose
Implements the Atmel AES hardware acceleration driver for skcipher and AEAD use cases. It handles queued async requests, chooses CPU or DMA data paths, supports ECB/CBC/CTR/GCM/XTS and optional authenc modes, probes hardware capabilities by version, and coordinates with the Atmel SHA driver for authenticated encryption.

## Important APIs/Data Structures
- `struct atmel_aes_dev`: central device state with MMIO base, queue, tasklets, DMA channels, shared bounce buffer, active request/context pointers, flags, capabilities, and resume callbacks.
- Context types: `struct atmel_aes_base_ctx`, `struct atmel_aes_ctx`, `struct atmel_aes_ctr_ctx`, `struct atmel_aes_gcm_ctx`, `struct atmel_aes_xts_ctx`, and optional `struct atmel_aes_authenc_ctx`.
- Request contexts: `struct atmel_aes_reqctx` plus optional `struct atmel_aes_authenc_reqctx`, which carry mode bits, saved IV data, authenc digest state, and fallback requests.
- Queue/dispatch helpers: `atmel_aes_handle_queue()`, `atmel_aes_complete()`, `atmel_aes_queue_task()`, `atmel_aes_done_task()`, `atmel_aes_irq()`.
- Transfer helpers: `atmel_aes_cpu_start()/cpu_transfer()`, `atmel_aes_dma_start()/dma_callback()`, `atmel_aes_map()/unmap()`, and CTR fragmentation helpers.
- Mode-specific engines: `atmel_aes_start()`, `atmel_aes_ctr_start()/transfer()`, GCM state machine functions `atmel_aes_gcm_*`, XTS functions `atmel_aes_xts_*`, and authenc callbacks `atmel_aes_authenc_*`.
- Registration/probe helpers: `atmel_aes_get_cap()`, `atmel_aes_register_algs()`, `atmel_aes_probe()`, `atmel_aes_remove()`.

## Control Flow
Probe allocates `struct atmel_aes_dev`, maps registers, requests the IRQ, enables and version-probes the clocked hardware, derives capability flags from `AES_HW_VERSION`, optionally defers until the SHA authenc helper is ready, allocates the shared bounce buffer and DMA channels, places the device on a global list, and registers the supported algorithms. Per-transform init binds the first available AES device and chooses a `start` callback based on mode. Request entry points validate lengths and keys, save mode bits into the request context, and enqueue via `atmel_aes_handle_queue()`. Once dequeued, the device marks itself busy and calls the selected `start` routine. Standard block modes program `AES_MR`, key, and IV, then choose CPU or DMA depending on alignment and threshold. CTR mode may fragment requests to avoid the hardware’s 16-bit counter overflow. GCM runs a multi-stage state machine: derive `J0`, stream AAD, process text, then generate or verify the tag. XTS first encrypts the tweak, reverses its byte order per hardware quirk, then processes text. Authenc schedules ownership of the SHA helper, initializes HMAC state over associated data, performs AES-CBC data movement with PLIP enabled, and then finalizes the digest for tag copy/verification. Completion disables the clock, updates IV chaining state, optionally completes the crypto request, and schedules the next queued request.

## Dependencies
- Atmel AES register definitions from `atmel-aes-regs.h`.
- Linux crypto skcipher/aead frameworks, DMAengine, scatterwalk helpers, and clock/IRQ/platform infrastructure.
- GCM/XTS/authenc helpers from kernel crypto core.
- Optional coordination with `atmel-authenc.h` / `atmel-sha.c` when authenc capability is present.

## Integration Points
- Registers multiple crypto algorithms into `/proc/crypto`: base AES skciphers, optional `gcm(aes)`, optional `xts(aes)`, and optional `authenc(hmac(sha*),cbc(aes))` variants.
- Uses a single device list so transform initialization can bind algorithm instances to probed hardware.
- Shares request lifecycle with the generic crypto async queue but owns its own per-device queue and tasklet scheduling.
- Depends on the SHA driver’s exported authenc helpers for SPLIP-style authenticated encryption.

## Risks
- The driver has several independent state machines layered together (queueing, CPU/DMA transport, CTR fragmentation, GCM, XTS, authenc). Small changes can break only a rare path and remain invisible without broad mode coverage.
- DMA alignment checks temporarily rewrite scatterlist lengths and must always restore them; leaks here can corrupt later users of the same sg list.
- GCM and authenc both combine staged register programming with buffer padding and tag verification, making boundary cases like empty AAD/text or truncated auth tags particularly sensitive.
- The implementation assumes one AES IP per SoC when binding transforms; multi-instance hardware would require structural changes.

## Test/Build Signals
- Build signals include successful compilation with DMAengine, AEAD, XTS, and optional authenc support enabled.
- Runtime signals include probe logs showing the AES version and DMA channel names, `/proc/crypto` entries for the advertised algorithms, and correct operation across CPU and DMA thresholds.
- High-value tests cover CBC IV chaining, CTR long-message fragmentation, GCM empty/non-empty AAD handling, XTS non-block-multiple fallback, and authenc tag verification failures returning `-EBADMSG`.
