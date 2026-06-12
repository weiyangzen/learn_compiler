# Research: sources/linux/drivers/crypto/bcm/cipher.c

## Purpose
This file is the main Broadcom iProc SPU crypto driver implementation. It translates Linux crypto API skcipher, ahash/HMAC, and AEAD requests into Broadcom SPU mailbox messages, handles chunking for hardware payload limits, selects variant-specific SPU/SPU2 formatting helpers, and registers a wide algorithm surface for DES/3DES/AES, AEAD constructions, and hash families.

## Important APIs/Data Structures
- Global singleton `iproc_priv`: owns platform, mailbox, counters, hardware function table, and registered-channel state.
- Request builders:
  - `handle_skcipher_req()` / `handle_skcipher_resp()`
  - `handle_ahash_req()` / `handle_ahash_resp()` / `ahash_req_done()`
  - `handle_aead_req()` / `handle_aead_resp()`
- Scatterlist/message helpers: `spu_skcipher_{tx,rx}_sg_create()`, `spu_ahash_{tx,rx}_sg_create()`, `spu_aead_{tx,rx}_sg_create()`, and `mailbox_send_message()`.
- Transform/request lifecycle helpers: `generic_cra_init()`, `skcipher_init_tfm()`, `ahash_cra_init()`, `aead_cra_init()`, plus the many `setkey`, `init`, `update`, `final`, `digest`, and encrypt/decrypt wrappers.
- Variant bridge: `spu_functions_register()` populates the `spu_hw` function-pointer table with SPU-M or SPU2 implementations from other files.
- Algorithm catalog: `driver_algs[]` contains the supported AEAD, skcipher, and ahash registrations plus per-algorithm metadata and capability filters.

## Control Flow
- Probe stores the platform device in the singleton, reads device-tree resources and mailbox count, initializes mailbox ownership, derives BCM header usage from hardware type, registers the SPU/SPU2 function table, initializes counters/debugfs, and registers supported crypto algorithms.
- Per-transform init records the algorithm metadata into `iproc_ctx_s`, computes a hardware max payload using `spu_hw`, increments session counters, and allocates fallback AEAD state where required.
- `setkey` paths pre-validate DES/3DES/AES keys, store auth or cipher keys in the context, and prebuild the reusable SPU request-header template so request submission can patch only length/IV-specific fields.
- skcipher requests use `skcipher_enqueue()` to initialize request cursors, select a mailbox channel round-robin, and submit the first chunk with `handle_skcipher_req()`. Large requests are split across multiple SPU messages, with CBC/CTR IV state updated between chunks.
- ahash/HMAC requests use `ahash_enqueue()` and `handle_ahash_req()` to support streaming updates, carry incomplete trailing blocks across non-final updates, and optionally fall back to software `shash` for hardware gaps.
- AEAD requests use `aead_enqueue()` and `handle_aead_req()` to format associated data, IV/salt layout, padding, digest/tag placement, and ESP/RFC variants. Some corner cases route to software fallback.
- Mailbox receive completion enters `spu_rx_callback()`, which validates SPU status, dispatches to the correct response handler based on algorithm type, and either schedules the next chunk or finalizes the request with `finish_req()`.
- Remove walks the algorithm table, unregisters only entries that were actually registered, and releases debugfs and mailbox resources.

## Dependencies
- Linux crypto API for skcipher, aead, ahash, HMAC, authenc, AES, DES/3DES, SHA1/2/3, and MD5 primitives.
- Linux mailbox framework, including Broadcom-specific `brcm_message` transport objects.
- Broadcom local helpers in `util.h`, `spu.h`, `spum.h`, and `spu2.h`.
- Device-tree matching and MMIO mapping for SPU/SPU2 register banks.
- Kernel worker/locking infrastructure: atomics, SG helpers, sleep/retry logic, and debugfs.

## Integration Points
- Matches DT compatibles `brcm,spum-crypto`, `brcm,spum-nsp-crypto`, `brcm,spu2-crypto`, and `brcm,spu2-v2-crypto`.
- Registers a broad family of crypto algorithms, including:
  - AEAD: GCM/CCM and ESP/authenc variants
  - skcipher: DES/3DES/AES ECB/CBC plus AES CTR/XTS
  - ahash/HMAC: MD5, SHA1, SHA224/256/384/512, SHA3 variants, XCBC, and CMAC, with registration filtered by hardware subtype
- Uses the `spu_hw` callback table so the high-level request flow can stay common while message layout differs between SPU-M and SPU2.
- Exposes runtime tuning via module params `cipher_pri`, `hash_pri`, `aead_pri`, and debug logging toggles.

## Risks
- The implementation is singleton-centric (`iproc_priv`), so shared mutable state like counters, mailbox channels, and header length is globally coupled across all transforms.
- Chunked request processing relies on correct SG cursor maintenance and mode-specific IV rollover; mistakes here would only appear on multi-message requests, not simple single-chunk vectors.
- Mailbox backpressure is handled with bounded retry loops only when `CRYPTO_TFM_REQ_MAY_SLEEP` is set; atomic callers receive failures instead of transparent retry.
- Hardware support is intentionally uneven: some algorithms are skipped on older subtypes, some hash modes fall back to software, and AEAD corner cases require fallback. Callers may see behavior differences across DT-matched hardware variants.
- `aead_do_fallback()` prepares a `subreq` but returns `crypto_aead_encrypt(req)` / `crypto_aead_decrypt(req)` on the original request object, which is a subtle maintenance hotspot and worth extra scrutiny during any fallback-path changes.
- The file is large and multiplexes skcipher, hash, and AEAD logic in one translation unit, which increases the chance of cross-feature regressions when protocol details change.

## Test/Build Signals
- Build-time signals include successful registration of the large `driver_algs[]` table and correct linkage with `util.o`, `spu.o`, and `spu2.o` from the Broadcom Makefile.
- Probe-time signals are mailbox initialization, DT parsing, hardware-function registration, and per-algorithm registration success.
- Runtime counters and debugfs setup provide observability for bytes processed, operation counts, setkey counts, mailbox retries/failures, and bad ICV events.
- There are no in-file standalone tests, but the source is structured to be exercised by generic kernel crypto selftests through the registered algorithm names and by targeted fallback-path coverage for variant-specific limitations.
