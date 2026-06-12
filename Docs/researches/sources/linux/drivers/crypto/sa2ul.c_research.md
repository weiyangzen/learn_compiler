# Research: sources/linux/drivers/crypto/sa2ul.c

## Purpose
This file implements the Texas Instruments K3 SA2UL/SA3UL crypto accelerator driver. It programs security contexts and command labels for the hardware packet engine, uses DMA channels to feed packets and retrieve results, and registers Linux crypto algorithms for skcipher, ahash, and AEAD operations with selective software fallback for unsupported data sizes.

## Important APIs and Data Structures
- `struct sa_req`: normalized per-operation description passed into the shared DMA execution path.
- `struct sa_crypto_data`: device-wide state with MMIO base, match data, security-context pool, context bitmap, and three DMA channels (`rx1`, `rx2`, `tx`).
- `struct sa_ctx_info`: per-direction security-context buffer plus command label template, update metadata, and EPIB words.
- `struct sa_tfm_ctx`: per-transform state holding encryption/decryption contexts, fallback transforms, auth scratch, and IV metadata.
- `sa_init_sc()`: builds and swizzles hardware security contexts, assigns ownership, fills SCCTL and SWINFO metadata, and stores context in DMA pool memory.
- `sa_format_cmdl_gen()` / `sa_update_cmdl()`: create and patch command labels with lengths, offsets, IVs, AAD, and auth parameters.
- `sa_run()`: common execution engine that selects the receive DMA channel by packet size, maps/splits SGs, attaches metadata, submits TX/RX descriptors, and returns `-EINPROGRESS`.
- `sa_cipher_run()`, `sa_sha_run()`, and `sa_aead_run()`: algorithm-family front ends that validate sizes and configure `sa_req`.
- `sa_ul_probe()` / `sa_ul_remove()`: platform lifecycle.

## Control Flow
Probe allocates `sa_crypto_data`, selects SoC capabilities via DT match data, maps registers, enables runtime PM, creates a DMA pool for security contexts, requests/configures `rx1`, `rx2`, and `tx` DMA channels, enables SA engines through `SA_ENGINE_ENABLE_CONTROL`, registers supported algorithms, and populates child devices from DT.

TFM initialization allocates security-context IDs and DMA-backed security-context buffers. Skcipher setup (`sa_cipher_cra_init()` plus `sa_*_setkey()`) and AEAD/hash setup (`sa_sha_*`, `sa_cra_init_aead*`) prepare fallback transforms, fill algorithm-specific `algo_data`, build encryption/decryption security contexts, and generate reusable command-label templates. Requests then arrive at `sa_encrypt()/sa_decrypt()`, `sa_sha_*()`, or `sa_aead_encrypt()/decrypt()`, which either fall back immediately for unsupported lengths or populate `sa_req` and call `sa_run()`.

`sa_run()` clones the template command label, applies per-request updates, tags request type/subtype, maps SGs for DMA, optionally trims SGs with `sg_split()`, prepares RX and TX slave descriptors, writes metadata/EPIB through `dmaengine_desc_get_metadata_ptr()`, submits both directions, and starts DMA. Completion happens in family-specific callbacks such as `sa_aes_dma_in_callback()`, `sa_sha_dma_in_callback()`, and `sa_aead_dma_in_callback()`, which sync memory back to CPU, extract IVs or digests from metadata when needed, free DMA bookkeeping, and complete the original Linux crypto request.

## Dependencies
- Linux crypto APIs for skcipher, ahash, and aead, including `authenc`, `shash`, and fallback transforms.
- DMA engine APIs with descriptor metadata support.
- DMA pools for persistent security-context allocation.
- Device tree match data controlling supported algorithm bitmasks for AM654/J721E versus AM64/AM62 families.
- Runtime PM and child-device population helpers.
- Constants, enums, and layout structs declared in `sa2ul.h`.

## Integration Points
- Registers up to nine algorithms from `sa_algs[]`: AES-CBC, AES-ECB, 3DES-CBC, 3DES-ECB, SHA1, SHA256, SHA512, and authenc(HMAC-SHA1/SHA256 + AES-CBC).
- SoC capability gating is explicit through `supported_algos` bits in `am654_match_data` and `am64_match_data`.
- Uses three named DMA channels from firmware/DT: `rx1`, `rx2`, and `tx`.
- Populates child devices under the SA node and creates device links with `device_link_add()`, so this driver acts as both crypto provider and parent for related SA subdevices.
- Uses software fallback transforms for sizes above `U16_MAX` and for the documented unsafe 240..255-byte region where hardware receive-channel selection is unreliable.

## Risks
- The execution path depends on DMA descriptor metadata semantics; a DMA engine without compatible metadata behavior would break IV or digest extraction.
- Security-context allocation tracks an incrementing `sc_id` count plus a bitmap. Any mismatch between bitmap maintenance and context free paths could exhaust IDs or leak pool buffers.
- Hardware has a documented “unsafe” packet-size window from 240 to 255 bytes; correctness depends on each algorithm path honoring that fallback rule consistently.
- The file carries complex mixed responsibilities: context construction, crypto API glue, SG surgery, DMA submission, and platform enablement. Small changes can have cross-cutting side effects.
- AEAD and hash correctness rely on command-label update metadata (`sa_cmdl_upd_info`) staying in sync with hardware command-label layout.

## Test and Build Signals
- Build signals: `module_platform_driver(sa_ul_driver)` and DT table `of_match` target `ti,j721e-sa2ul`, `ti,am654-sa2ul`, `ti,am64-sa2ul`, and `ti,am62-sa3ul`.
- Registration signals: `sa_register_algos()` records successful per-algorithm registration with a `registered` flag for clean unwind.
- Runtime signals: debug dumps of security contexts (`sa_dump_sc`) and detailed probe errors around DMA-channel acquisition and PM bring-up aid diagnosis.
- Error signals: unsupported lengths go to fallback, zero-length hash requests return precomputed digest constants, and DMA prep failures return `-EINVAL` or DMA mapping errors directly.
