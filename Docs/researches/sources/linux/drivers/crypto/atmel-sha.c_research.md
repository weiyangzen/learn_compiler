# Research: sources/linux/drivers/crypto/atmel-sha.c

## Purpose
Implements the Atmel SHA hardware acceleration driver for SHA1/SHA2 hashing, optional HMAC offload, and an exported authenc helper interface used by the Atmel AES driver. It manages queued ahash requests, chooses CPU, PDC, or DMA transfer strategies, restores partial hash state when hardware supports UIHV, and exposes auxiliary services for combined AES+HMAC flows.

## Important APIs/Data Structures
- `struct atmel_sha_dev`: per-device state with MMIO base, request queue, tasklets, DMA channel, flags, active request pointer, completion callbacks, capability bits, and version data.
- `struct atmel_sha_reqctx`: per-request digest state, byte counters, buffer/padding workspace, DMA address, sg walk state, block size, and algorithm flags.
- `struct atmel_sha_ctx` and `struct atmel_sha_hmac_ctx`: per-transform state for plain hashing and HMAC, including cached key material plus precomputed ipad/opad buffers.
- Queue/transport helpers: `atmel_sha_handle_queue()`, `atmel_sha_start()`, `atmel_sha_done()`, `atmel_sha_complete()`, IRQ/tasklet handlers, and CPU/DMA/PDC transmit helpers.
- State serialization: `atmel_sha_export()` / `atmel_sha_import()`.
- HMAC state machine: `atmel_sha_hmac_setup()`, `atmel_sha_hmac_init_done()`, `atmel_sha_hmac_final()`, `atmel_sha_hmac_digest2()`.
- Exported authenc bridge API: `atmel_sha_authenc_is_ready()`, `atmel_sha_authenc_spawn()`, `atmel_sha_authenc_schedule()`, `atmel_sha_authenc_init()`, `atmel_sha_authenc_final()`, `atmel_sha_authenc_abort()`.
- Capability/probe helpers: `atmel_sha_get_cap()`, `atmel_sha_register_algs()`, `atmel_sha_dma_init()`, `atmel_sha_probe()`, `atmel_sha_remove()`.

## Control Flow
Probe allocates the SHA device, maps registers, requests the IRQ, prepares the clock, reads `SHA_HW_VERSION`, derives capability flags, optionally acquires a DMA channel, adds the device to a global list, and registers the supported ahash algorithms. Plain-hash transform init sets request size and `atmel_sha_start()` as the queue entry point. Request `init` records algorithm-specific block size and flags; `update` either buffers short data locally or enqueues a hardware operation; `final` marks finup and either completes from buffered state or enqueues the final block. `atmel_sha_start()` enables the hardware and calls `atmel_sha_update_req()` or `atmel_sha_final_req()`, which choose CPU or DMA/PDC transmit paths based on thresholds, alignment, and whether padding or scatterlist continuation is required. Interrupts set output-ready flags and schedule a tasklet, which resumes the transport state machine until the digest can be copied and the request completed. HMAC setup optionally prehashes oversized keys, derives ipad/opad hashes, restores state using UIHV when available, and then reuses the standard update/final machinery. The authenc bridge allocates private HMAC transforms, schedules SHA ownership for the AES driver, hashes associated data, and finally extracts the digest into AES-managed buffers before notifying the AES callback.

## Dependencies
- Atmel SHA register definitions from `atmel-sha-regs.h`.
- Linux ahash, DMAengine, platform, clock, IRQ, scatterwalk, and crypto helper APIs.
- Optional coupling to `atmel-authenc.h` and the Atmel AES driver through exported GPL symbols.
- Version-specific hardware features such as UIHV, HMAC, SHA224, SHA384/512, DMA, and dual buffering.

## Integration Points
- Registers standard algorithms `sha1`, `sha224`, `sha256`, `sha384`, `sha512` depending on hardware capabilities.
- Optionally registers `hmac(sha*)` algorithms and exposes an additional internal authenc helper API for the AES driver.
- Uses a global device list so transforms can lazily bind to the first available SHA engine.
- The authenc helper path is effectively a private subsystem layered on top of the same queue/IRQ infrastructure as public ahash requests.

## Risks
- The driver has overlapping CPU, PDC, DMA, HMAC, and authenc state machines; subtle flag interactions such as `SHA_FLAGS_RESTORE`, `SHA_FLAGS_PAD`, `SHA_FLAGS_CPU`, and `force_complete` are easy to break.
- UIHV availability changes the concurrency model: without it, partial digest state cannot be restored, so assumptions around concurrent requests are hardware-version sensitive.
- Several paths temporarily mutate scatterlist lengths or keep DMA mappings alive across interrupts; cleanup mismatches can corrupt later consumers or leak mappings.
- The authenc helper exports internal sequencing to another driver, so changes in callback timing or request-size layout would break AES authenc integration even if standalone hashing still worked.

## Test/Build Signals
- Build signals include successful compilation with plain ahash, optional HMAC, DMAengine, and exported authenc symbols.
- Runtime signals include probe logs with SHA version and DMA channel usage, `/proc/crypto` entries for the supported digest/HMAC algorithms, and correct operation for incremental hashing with export/import.
- High-value tests cover short buffered updates, DMA-aligned long messages, HMAC with keys larger than the hash block size, SHA224/SHA384/SHA512 capability gating by version, and AES authenc flows that rely on the exported helper API.
