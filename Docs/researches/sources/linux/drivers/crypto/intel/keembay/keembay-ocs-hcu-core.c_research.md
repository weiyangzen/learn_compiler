# Research: sources/linux/drivers/crypto/intel/keembay/keembay-ocs-hcu-core.c

## Purpose
This file is the Crypto API-facing half of the Keem Bay OCS HCU driver. It turns the low-level hash engine into async `ahash` and HMAC algorithms, manages incremental hash state, prepares DMA-linked lists, and registers the SHA/SM3 algorithm set.

## Important APIs/Data Structures
- `struct ocs_hcu_ctx` stores transform-level state: bound device, optional HMAC key, and flags identifying SM3/HMAC transforms.
- `struct ocs_hcu_rctx` stores request-level state: flags, selected algorithm, DMA list, intermediate hash context, block buffer, SG iteration state, and DMA mapping bookkeeping.
- `kmb_ocs_hcu_init/update/final/finup/digest/export/import/setkey` implement the `ahash` contract.
- `ocs_hcu_algs[]` is the registration table for SHA256, SHA384, SHA512, SM3, their HMAC forms, and optional SHA224/HMAC-SHA224 variants.

## Control Flow
- Request setup binds the first available HCU device and initializes an `ocs_hcu_hash_ctx`.
- Update flow buffers partial blocks, DMA-maps block-aligned data, calls `ocs_hcu_hash_update()` from `ocs-hcu.c`, then preserves leftover bytes for the next update.
- Final/finup flow either issues `ocs_hcu_hash_final()` for empty-finalize or prepares DMA and calls `ocs_hcu_hash_finup()` when data remains.
- HMAC can run in two modes: full hardware HMAC for final requests, or software-managed ipad/opad handling around hardware hashing for incremental cases.
- Probe allocates the device, maps registers, requests IRQs, starts `crypto_engine`, inserts the device in a global list, and registers all `ahash` algorithms; remove unregisters and tears down in reverse.

## Dependencies
- Linux `ahash` and `crypto_engine` APIs, plus HMAC/SHA/SM3 helpers.
- The low-level HCU helper API from `ocs-hcu.h`/`ocs-hcu.c`.
- DMA mapping, scatterwalk, platform driver, IRQ, OF, and completion support.

## Integration Points
- Matches OF compatible `intel,keembay-ocs-hcu`.
- Presents standard algorithm names (`sha256`, `hmac(sha512)`, `sm3`, etc.) with `-keembay-ocs` driver names.
- Uses `ahash_request_ctx_dma()` state across chained requests, so higher-level callers get ordinary incremental-hash semantics.

## Risks
- Incremental hashing is buffer-heavy and stateful; mistakes in `sg_data_total`, `sg_data_offset`, or `buf_cnt` would silently corrupt digests.
- The split between hardware HMAC and software ipad/opad fallback increases behavioral complexity and test surface.
- Sensitive key material and buffered message fragments live in request/transform contexts and require reliable zeroization on teardown.
- Like the other Keem Bay drivers, device discovery assumes a singleton list.

## Test/Build Signals
- Built when `CONFIG_CRYPTO_DEV_KEEMBAY_OCS_HCU` is enabled; SHA224 variants depend on the extra boolean.
- Runtime signals are successful platform probe and `ahash` registration for the expected digest/HMAC algorithms.
- Coverage should include multi-update hashing, export/import round trips, long HMAC keys that must be prehashed, and IRQ/DMA error propagation.
