# Research: sources/linux/drivers/crypto/intel/keembay/keembay-ocs-aes-core.c

## Purpose
This file is the Crypto API-facing half of the Keem Bay OCS AES/SM4 driver. It validates requests, manages transform and request contexts, prepares DMA-backed scatterlists, chooses software fallback paths, schedules work on `crypto_engine`, and registers the AES/SM4 skcipher and AEAD algorithms.

## Important APIs/Data Structures
- `struct ocs_aes_tctx` holds transform state: bound device, key material, cipher selection, and fallback cipher handles.
- `struct ocs_aes_rctx` tracks per-request DMA list descriptors, in-place state, CTS/CBC/GCM/CCM scratch buffers, and mapped SG counts.
- `kmb_ocs_sk_common()` and `kmb_ocs_aead_common()` are the main front doors for skcipher and AEAD requests.
- The static `algs[]` and `algs_aead[]` tables declare all `cbc/ctr/ecb/cts/gcm/ccm` variants for AES and SM4, with optional entries controlled by Kconfig.

## Control Flow
- Key setup goes through `kmb_ocs_sk_set_key()` or `kmb_ocs_aead_set_key()`. AES-192 intentionally routes to software fallback; AES-128/AES-256 and SM4 keys are stored locally.
- Request entry points validate lengths, IV presence, and mode-specific constraints, then pick the first available OCS device from a global list and enqueue work to the per-device crypto engine.
- DMA preparation is split into in-place and not-in-place helpers. They map scatterlists, build OCS DMA linked lists through `ocs_create_linked_list_from_sg()`, and handle special cases like CTS block swapping.
- Engine workers `kmb_ocs_aes_sk_do_one_request()` and `kmb_ocs_aes_aead_do_one_request()` invoke the low-level helper in `ocs-aes.c`, then clean up DMA state and finalize the Crypto API request.
- Probe allocates the device context, sets a 32-bit DMA mask, maps registers, requests the IRQ, starts `crypto_engine`, and registers algorithms; remove undoes that order.

## Dependencies
- Linux Crypto API for skcipher, AEAD, scatterwalk, and `crypto_engine`.
- The private low-level API in `ocs-aes.h`/`ocs-aes.c`.
- Platform-device, DMA-mapping, IRQ, and OF support.

## Integration Points
- Matches OF compatible `intel,keembay-ocs-aes`.
- Exposes Crypto API driver names such as `cbc-aes-keembay-ocs`, `gcm-sm4-keembay-ocs`, and optional `ecb/cts` aliases.
- Assumes only one device is present and caches it in the transform context after first lookup.

## Risks
- Single-device selection through `list_first_entry()` means empty-device cases depend on probe ordering and can fail badly if callers race before device registration.
- CTS decrypt support is complicated: it may copy via bypass mode, flip to in-place handling, and swap terminal blocks, so regression risk is high.
- AES-192 fallback behavior changes semantics and performance relative to hardware-backed keys, which tests must cover explicitly.
- DMA list allocation and SG mapping have many exit paths; cleanup correctness is critical.

## Test/Build Signals
- Built when `CONFIG_CRYPTO_DEV_KEEMBAY_OCS_AES_SM4` is enabled, with extra aliases gated by `..._ECB` and `..._CTS`.
- Runtime success is visible through platform probe, registered `*-keembay-ocs` skcipher/AEAD algorithms, and correct operation across in-place, out-of-place, zero-length, and fallback cases.
- Negative-path testing should cover invalid IV sizes, unsupported key lengths, CCM/GCM tag constraints, and CTS corner cases.
