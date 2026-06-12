# Research: sources/linux/drivers/crypto/stm32/stm32-hash.c

## Purpose
This file implements the STM32 hardware hash accelerator driver for asynchronous digests and HMACs. It supports multiple SoC variants and exposes MD5, SHA-1, SHA-224, SHA-256, SHA-384, SHA-512, SHA-3, and HMAC variants depending on the matched hardware capabilities, using a `crypto_engine` plus DMA-or-CPU streaming model with saved intermediate hardware context for incremental hashing.

## Important APIs/Data Structures
- `struct stm32_hash_ctx`: per-transform state containing the bound device pointer, optional fallback shash transform, flags, and cached HMAC key material.
- `struct stm32_hash_state`: exportable per-request hash state including flags, buffered partial block data, block size, and saved hardware context registers.
- `struct stm32_hash_request_ctx`: per-request execution state with digest buffer, SG pointers, DMA bookkeeping, data type, and embedded `stm32_hash_state`.
- `struct stm32_hash_pdata`: SoC capability/profile data describing algorithm encoding, supported algorithm tables, status-register presence, DMA support, secured-context behavior, empty-message quirks, and Ux500-specific behavior.
- `stm32_hash_init()/update()/final()/finup()/digest()`: Linux `ahash` entry points.
- `stm32_hash_prepare_request()` / `stm32_hash_unprepare_request()`: DMA-specific request alignment, temporary SG copy creation, partial-block buffering, and hardware-context save/restore boundary handling.
- `stm32_hash_one_request()`: crypto-engine callback that restores saved hardware context when needed, runs update/final processing, optionally polls in no-IRQ mode, and finalizes requests.
- `stm32_hash_update_req()` / `stm32_hash_final_req()`: choose between DMA and CPU data paths.
- `stm32_hash_register_algs()`: per-device algorithm registration based on the matched `pdata`.
- `algs_md5`, `algs_sha1`, `algs_sha224`, `algs_sha256`, `algs_sha384_sha512`, `algs_sha3`: algorithm descriptor groups.

## Control Flow
Probe allocates and initializes `struct stm32_hash_dev`, maps registers, selects `pdata` from the OF compatible, optionally requests a threaded IRQ or switches to polling mode, enables the clock and runtime PM, pulses reset when available, initializes DMA, adds the device to a global list, starts the crypto engine, derives DMA capability from hardware registers, and registers only the algorithm groups listed in the matched `pdata`.

At request start, `stm32_hash_init()` binds the request context to a device, derives the algorithm selector from digest size and SHA-3/HMAC flags, chooses CPU mode when DMA is unavailable or unsupported, initializes buffer and data-type state, and records whether HMAC is active. `stm32_hash_update()` may satisfy short inputs entirely in the software buffer; otherwise it enqueues an engine operation. `stm32_hash_final()` marks finalization and also enqueues through the engine. `stm32_hash_digest()` is simply `init` followed by `finup`.

The engine callback `stm32_hash_one_request()` performs runtime PM get, aligns DMA state with `stm32_hash_prepare_request()`, restores saved hardware context if the request was previously exported or partially processed, and runs either `stm32_hash_update_req()` or `stm32_hash_final_req()`. CPU mode uses direct MMIO transfer helpers; DMA mode builds aligned SGs, may allocate bounce pages for unaligned data, and sends one prepared portion while buffering any trailing partial block. Completion happens either asynchronously through the IRQ thread when `HASH_SR_OUTPUT_READY` fires or synchronously through polling mode. `stm32_hash_finish_req()` then copies digest registers into `rctx->digest`, handles Ux500 empty-message fallback via a software `shash` transform when needed, exports the digest to `req->result`, tears down DMA/bounce state, saves hardware context for incremental continuation, and drops runtime PM references.

## Dependencies
- Linux crypto engine and `ahash` internal APIs for request scheduling and algorithm registration.
- Optional fallback `shash` API on Ux500 for broken empty-message cases.
- DMA engine API for MDMA transfers and completion callbacks.
- Scatterlist/scatterwalk helpers for SG alignment, copying, and partial buffering.
- Platform-driver, OF match, threaded IRQ, clock, reset, and runtime PM infrastructure.
- Digest constant headers `md5.h`, `sha1.h`, `sha2.h`, and `sha3.h`.

## Integration Points
- Registers a SoC-specific subset of algorithms rather than a fixed universal set.
- Compatible strings map to four profiles: `stericsson,ux500-hash`, `st,stm32f456-hash`, `st,stm32f756-hash`, and `st,stm32mp13-hash`.
- Uses `crypto_engine_register_ahash()` per algorithm entry, enabling the driver to tailor exposed algorithms to the hardware profile.
- Shares global device-list selection through `stm32_hash_find_dev()` so transforms can resolve a concrete hardware instance lazily.
- Saves/imports `struct stm32_hash_state`, allowing standard `ahash` export/import workflows to preserve in-progress hardware-backed state.

## Risks
- DMA preparation logic is complex and explicitly contains an unresolved branch: if buffered trailing data exceeds one block, the code logs `FIXME: add support of this case` and fails with `-ENOMEM`.
- Behavior differs materially across SoCs: Ux500 lacks the normal status register, needs fallback for empty messages, and disables DMA mode despite some shared code paths.
- Incremental hashing correctness depends on saving and restoring hardware context registers accurately in `stm32_hash_unprepare_request()` and `stm32_hash_one_request()`.
- HMAC key handling is limited to `HASH_MAX_KEY_SIZE`; oversized keys are rejected with `-ENOMEM` rather than being hashed down as in some other drivers.
- Polling mode and IRQ mode have different completion mechanics, so regressions can hide in systems that only exercise one mode.

## Test/Build Signals
- Build is controlled by `CONFIG_CRYPTO_DEV_STM32_HASH` and depends on the local Makefile plus selected digest framework symbols from Kconfig.
- Probe-time success should show clock enablement, optional DMA initialization, engine start, and a log like `Init HASH done HW ver ... DMA mode ...`.
- Runtime tests should cover plain digest and HMAC operations, export/import across update/final sequences, empty-message handling on Ux500-style profiles, SHA-3 on STM32MP13, and both DMA-capable and forced-CPU paths.
- Alignment-sensitive SG tests are especially important because the driver dynamically allocates bounce buffers and changes request segmentation when inputs are not DMA-safe.
