# Research: sources/linux/drivers/crypto/ccree/cc_hash.c

## Purpose
This file implements the CryptoCell `ahash` frontend for plain hash, HMAC, AES-XCBC-MAC, and AES-CMAC algorithms. It owns per-transform context setup, request-state import/export, SRAM initialization of larval digests and digest-length constants, algorithm registration, and the descriptor sequences that drive the hardware for digest, update, final, and setkey operations.

## Important APIs/Data Structures
- `struct cc_hash_ctx`: per-transform state holding DMA-mapped digest/opad buffers, key parameters, selected hardware/hash modes, digest length encoding width, and HMAC/MAC mode flags.
- `struct ahash_req_ctx`: per-request state from `cc_hash.h`; this file fills its digest buffers, staged input buffers, DMA addresses, and MLLI bookkeeping.
- `struct cc_hash_handle`: driver-global SRAM offsets for digest-length constants and larval digests plus the list of registered algorithms.
- `struct cc_hash_template` and `driver_hash[]`: declarative table mapping Linux crypto names to CryptoCell modes, digest sizes, block sizes, minimum hardware revisions, and callback vectors.
- Entry points: `cc_hash_init`, `cc_hash_update`, `cc_hash_final`, `cc_hash_finup`, `cc_hash_digest`, `cc_hash_setkey`, `cc_xcbc_setkey`, `cc_cmac_setkey`, `cc_mac_update`, `cc_mac_final`, `cc_mac_finup`, `cc_mac_digest`, `cc_hash_export`, `cc_hash_import`, `cc_hash_alloc`, `cc_hash_free`, `cc_init_hash_sram`.
- Descriptor helpers: `cc_setup_xcbc`, `cc_setup_cmac`, `cc_set_desc`, `cc_restore_hash`, `cc_fin_hmac`, `cc_fin_result`, and address helpers `cc_larval_digest_addr` / `cc_digest_len_addr`.

## Control Flow
- Transform initialization flows through `cc_cra_init`, which copies the template-selected mode fields into `cc_hash_ctx`, sizes the request context, computes the hardware digest-length width, and DMA-maps the long-lived context buffers with `cc_alloc_ctx`.
- Request initialization uses `cc_hash_init` and `cc_init_req` to reset per-request state. Plain hash requests copy larval digests into the request buffer; HMAC requests copy precomputed ipad/opad material or MAC state from the transform context.
- One-shot hashing uses `cc_hash_digest`: map request state and result buffers, map source SG data through buffer-manager helpers, load initial state/length, emit input descriptors via `cc_set_desc`, optionally run the HMAC outer-hash path, then submit with `cc_send_request`.
- Incremental hashing uses `cc_hash_update` to restore digest and length from the request context, process mapped input, and write updated state back into the request buffers for later `final`/`finup`.
- Finalization goes through `cc_do_finup`, which restores running state, asks hardware to pad the message, optionally performs the HMAC outer digest, and writes the final digest to the caller result buffer.
- HMAC setkey in `cc_hash_setkey` either hashes an overlong key or zero-pads a short key, stores the normalized key into `opad_tmp_keys_buff`, then synchronously derives the ipad and opad digests that future requests clone into their request contexts.
- XCBC/CMAC have dedicated setkey and update/final paths. `cc_xcbc_setkey` derives K1/K2/K3 with AES encryptions; `cc_cmac_setkey` copies the AES key into the persistent buffer; runtime operations route through `cc_mac_update`, `cc_mac_final`, `cc_mac_finup`, and `cc_mac_digest`.
- Driver bring-up uses `cc_hash_alloc` to allocate SRAM space, copy digest constants into SRAM with `cc_init_hash_sram`, instantiate template-backed `ahash_alg` objects, and register them with the Linux crypto API. `cc_hash_free` unregisters everything.

## Dependencies
- Linux crypto core types and registration APIs from `<crypto/hash.h>` and `<crypto/internal/hash.h>`.
- DMA mapping, scatterlist handling, completions, and device logging from kernel core APIs.
- `cc_request_mgr.h`: asynchronous and synchronous hardware submission.
- `cc_buffer_mgr.h`: SG-to-DLLI/MLLI mapping and unmapping for hash requests.
- `cc_sram_mgr.h`: allocation of on-chip SRAM and descriptor emission for constant copies.
- `cc_hw_queue_defs.h` transitively via request-manager and other headers for descriptor field setters.
- Unlisted driver headers such as `cc_driver.h` provide revision checks, register access, algorithm constants, and driver-global state.

## Integration Points
- Consumed by the Linux crypto subsystem through registered `ahash_alg` instances for `sha1`, `sha224`, `sha256`, `sha384`, `sha512`, `md5`, `sm3`, `hmac(*)`, `xcbc(aes)`, and `cmac(aes)` when the hardware revision and standards mask allow them.
- Tightly coupled to `cc_request_mgr.c` for queueing and completion and to `cc_pm.c` indirectly because request submission acquires runtime PM references.
- Uses SRAM offsets initialized by `cc_sram_mgr.c` and reloaded on resume by `cc_pm_resume`.
- Shares DMA buffer conventions and request-context layout with the buffer manager; descriptor generation assumes its SG mapping functions chose the correct `data_dma_buf_type`.

## Risks
- DMA-mapping failures are handled, but many paths have multiple resources live at once; cleanup ordering is subtle and regressions here would leak mappings or leave stale buffers.
- Algorithm correctness depends on hardware-specific descriptor details such as endian handling, SHA-384/512 hi/lo larval ordering, and SM3’s special engine select bit. Small changes can silently corrupt digests.
- `cc_hash_import` validates the export magic and buffered-byte count but trusts the rest of the serialized state; malformed imported state can still restore nonsensical digest/length combinations.
- Registration is revision-gated. Incorrect `min_hw_rev` or `std_body` metadata would expose unsupported algorithms or hide valid ones.
- Resume handling relies on `cc_init_hash_sram` rewriting constants after power loss. If that step is skipped or partially fails, later hash requests can read invalid SRAM state.

## Test/Build Signals
- Build-time signal is strong: this file is the only implementation for the public prototypes declared in `cc_hash.h`, so missing helpers or type drift should fail compilation quickly.
- Runtime signal comes from successful registration of the advertised `ahash` algorithms and from end-to-end digest/HMAC/XCBC/CMAC tests across one-shot, update/final, finup, zero-length, import/export, and large-key HMAC cases.
- Hardware-revision coverage matters: SHA-384/512 need revision `>= 712`, and SM3 needs `>= 713`.
- Power-management regression testing should include suspend/resume followed by hash operations to confirm SRAM constants are rebuilt correctly.
