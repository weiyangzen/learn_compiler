# Research: sources/linux/drivers/crypto/axis/artpec6_crypto.c

## Purpose
This file implements the Axis ARTPEC6/ARTPEC7 crypto engine driver using the Linux asynchronous crypto API. It exposes hardware-backed AES skcipher operations, AEAD modes, and SHA/HMAC hashing, translating each request into PDMA descriptor rings plus per-packet metadata understood by the on-chip crypto block.

## Important APIs/Data Structures
- `struct artpec6_crypto`: global device state with MMIO base, pending/queued request lists, DMA-descriptor slab cache, tasklet, timer, and variant selection.
- `struct artpec6_crypto_dma_descriptors`: aligned OUT/IN/status descriptor arrays, DMA mapping ledger, and bounce-buffer list used for one hardware submission.
- `struct artpec6_crypto_req_common`: common async request wrapper carrying the DMA descriptor bundle, completion callback, and request linkage.
- `struct artpec6_hash_request_context`, `struct artpec6_crypto_request_context`, and `struct artpec6_crypto_aead_req_ctx`: per-request state for hash, skcipher, and AEAD flows.
- `struct artpec6_cryptotfm_context`: per-transform keying state, metadata word, crypto mode tag, and CTR fallback cipher.
- PDMA descriptor structures (`pdma_descr`, `pdma_stat_descr`) and the hardware metadata bitfields/macros that encode cipher/hash operations without a conventional register programming interface.
- Core entry points: `artpec6_crypto_prepare_crypto()`, `artpec6_crypto_prepare_aead()`, `artpec6_crypto_prepare_hash()`, `artpec6_crypto_submit()`, `artpec6_crypto_task()`, and `artpec6_crypto_irq()`.

## Control Flow
- Probe enforces a single active device, matches ARTPEC6 vs ARTPEC7 from OF data, maps registers, allocates the DMA descriptor cache and aligned helper buffers, initializes hardware, requests the IRQ, stores a global device pointer, and registers ahash, skcipher, and AEAD algorithm tables.
- User-facing crypto entry points (`artpec6_crypto_encrypt/decrypt`, AEAD encrypt/decrypt, hash init/update/final/digest) populate the appropriate request context, select the completion routine, build DMA descriptors, and submit through `artpec6_crypto_submit()`.
- Submission either starts DMA immediately by appending to the pending list or backlogs the request on a software queue if the hardware FIFO is considered busy.
- Descriptor preparation is protocol-specific:
  - skcipher preparation emits key-load metadata, key payload, cipher metadata, IV/tweak, source payload, and optional CTR padding.
  - AEAD preparation builds descriptor streams for associated data, IV formatting, plaintext/ciphertext, tag placement, and hardware-specific CCM/GCM padding rules.
  - hash preparation supports incremental hashing by carrying partial blocks, preserving digest state across updates, and optionally switching to HMAC workflows.
- Interrupt handling acknowledges PDMA events, triggers a status flush when only data completion has arrived, and schedules the tasklet once the end-of-packet flush interrupt is seen.
- The tasklet checks status descriptors of pending requests in order, moves completed jobs to a local completion list, refills hardware from the software queue, unmaps DMA, copies any bounce-buffered output back to scatterlists, destroys temporary DMA state, and invokes completion callbacks outside the spinlock.
- Completion routines perform mode-specific postprocessing such as CBC IV update, AEAD tag comparison on decrypt, or final hash result export.
- Removal unregisters algorithms, shuts down IRQ/tasklet/timer state, disables hardware, destroys the DMA cache, and removes debugfs state.

## Dependencies
- Linux crypto subsystems: `crypto/internal/skcipher.h`, `crypto/internal/aead.h`, `crypto/internal/hash.h`, AES/GCM/XTS/SHA helper headers.
- Platform driver, OF match, IRQ, tasklet, timer, and DMA-mapping infrastructure.
- Debug/test support through `debugfs` and optional `CONFIG_FAULT_INJECTION`.
- Scatterlist and DMA APIs, especially `sg_phys`, `dma_map_page`, `dma_sync_single_for_cpu`, and `sg_pcopy_*` helpers.

## Integration Points
- Matches `axis,artpec6-crypto` and `axis,artpec7-crypto`.
- Registers algorithm tables covering SHA1, SHA256, HMAC-SHA256, AES ECB/CBC/CTR/XTS, and AEAD GCM/CCM variants via `crypto_register_ahashes`, `crypto_register_skciphers`, and `crypto_register_aeads`.
- Uses a global `artpec6_crypto_dev` and `dev_get_drvdata()` to let request helpers reach device state from transform/request callbacks.
- Integrates with kernel fault-injection and debugfs by exposing failure knobs such as `fail_status_read` and `fail_dma_array_full`.
- Falls back to software CTR when the 32-bit hardware counter would overflow, using a synchronously allocated fallback skcipher.

## Risks
- The driver is globally singleton by design (`artpec6_crypto_dev`), so it does not scale to multiple hardware instances without structural change.
- Completion ordering assumes status descriptors become nonzero in FIFO order; if hardware ever violates that ordering, the pending-list walk would stall behind the first incomplete job.
- The timer-based recovery path exists because hardware may signal end-of-packet flush before status memory is visible, indicating a known synchronization hazard between IRQs and DMA status writes.
- Descriptor capacity is fixed at 64 entries per direction; unusually fragmented scatterlists or padding-heavy AEAD layouts risk `-ENOSPC`.
- CTR mode does not fully model a 128-bit counter in hardware, forcing software fallback on wraparound-sensitive requests.
- AEAD decrypt correctness depends on software tag comparison after DMA completion rather than a hard-fail path from the engine itself.

## Test/Build Signals
- The file contains explicit fault-injection hooks and debugfs controls, which are the clearest built-in test surfaces present in the source.
- Runtime success signals include successful hardware initialization, IRQ registration, and algorithm registration during probe.
- Build success is coupled to the large static algorithm tables compiling cleanly and matching the expected crypto API callbacks.
- There are no local selftests in the file; confidence comes from kernel crypto API validation of the registered algorithm names and from exercising the debug/fault paths during driver bring-up.
