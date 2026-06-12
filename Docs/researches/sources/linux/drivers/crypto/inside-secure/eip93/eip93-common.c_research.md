# Research: sources/linux/drivers/crypto/inside-secure/eip93/eip93-common.c

## Purpose
- Implements the shared transport and hardware-adaptation layer for EIP93 cipher, AEAD, and HMAC-capable operations.
- Owns descriptor ring manipulation, scatterlist validation and bounce-buffer creation, SA formatting, DMA mapping, IV/state bookkeeping, error translation, and HMAC precomputation helpers.

## Important APIs/Data Structures
- `eip93_parse_ctrl_stat_err()` translates hardware result bits into Linux errno values, distinguishing authentication failures, padding failures, bus faults, descriptor ownership faults, and zero-length/block-size issues.
- `eip93_put_descriptor()` and `eip93_get_descriptor()` advance the software view of the command/result rings and keep the paired rings synchronized.
- `check_valid_request()` analyzes source and destination scatterlists, enforces alignment and block-size constraints, and may replace SGs with single-entry bounce buffers stored back into `struct eip93_cipher_reqctx`.
- `eip93_set_sa_record()` programs the hardware `struct sa_record` command words from abstract flags for cipher, hash, HMAC, and mode selection.
- `eip93_send_req()` prepares IV/state records, handles CTR counter-wrap splitting, allocates an async IDR slot, maps SGs for DMA, and emits descriptors through `eip93_scatter_combine()`.
- `eip93_unmap_dma()` and `eip93_handle_result()` reverse the request setup, including digest byte-order normalization for non-MD5 hashes and IV/state restoration.
- `eip93_hmac_setkey()` computes ipad/opad digests by creating an internal `ahash` transform named after the EIP93 hash implementation.

## Control Flow
- Request frontends first call `check_valid_request()`, which determines total source and destination lengths, validates SG geometry, and allocates/initializes bounce buffers when the request cannot satisfy hardware alignment rules directly.
- `eip93_send_req()` then initializes SA state for IV-based modes, including special handling for RFC3686 and manual split handling when CTR's 32-bit counter would overflow mid-request.
- The function allocates a small integer ID in `crypto_async_idr`, writes it plus descriptor flags into `user_id`, DMA-maps source and destination SGs, and delegates per-segment descriptor creation to `eip93_scatter_combine()`.
- `eip93_scatter_combine()` walks the mapped SGs, emits one hardware descriptor per contiguous transfer chunk, switches from overflow-prevention state to normal state after the split point, and marks the final descriptor with `EIP93_DESC_LAST`.
- On completion, the algorithm-specific callback calls `eip93_unmap_dma()` and `eip93_handle_result()`, which unmap SGs and SA state, copy bounce-buffer data back into the caller's destination SG when needed, and update the caller's IV from the saved hardware state.

## Dependencies
- Uses Crypto API helpers for AES CTR and HMAC setup, DMA mapping APIs, scatterlist helpers, IDR-backed async request tracking, and delay primitives.
- Depends on core EIP93 definitions from `eip93-main.h`, request/context definitions from `eip93-cipher.h` and `eip93-hash.h`, and hardware field encodings from `eip93-regs.h`.
- Assumes the driver core in `eip93-main.c` will consume descriptors from the hardware result ring and route the resulting async request back to the correct frontend callback.

## Integration Points
- This file is the central service layer used by `eip93-cipher.c`, `eip93-aead.c`, and indirectly by `eip93-hash.c` through `eip93_hmac_setkey()`.
- Descriptor IDs placed into `user_id` integrate with `eip93-main.c`, which retrieves the original `crypto_async_request` from `eip93->ring->crypto_async_idr`.
- HMAC key preprocessing allocates `sha*-eip93` or `md5-eip93` transforms, so it depends on the hash algorithms from `eip93-hash.c` being registered and functional.

## Risks
- `eip93_send_req()` stores `rctx->cdesc = &cdesc` where `cdesc` is stack-allocated; the current code only uses that pointer immediately inside `eip93_scatter_combine()`, but the lifetime is fragile and easy to misuse later.
- `eip93_scatter_combine()` busy-waits with repeated `usleep_range()` until ring space becomes available, which can amplify latency under sustained load.
- Bounce-buffer creation copies whole requests into temporary page-backed SGs when alignment rules are not met, increasing memory churn and making large request performance highly input-shape dependent.
- `eip93_hmac_setkey()` recursively relies on EIP93 hash transforms during EIP93 AEAD/HMAC setup; if hash registration is unavailable or partially broken, higher-level AEAD setup also fails.

## Test/Build Signals
- The file emits device error logs for unknown hardware status values and SG/ring anomalies, which are the main runtime observability points.
- Build success requires consistent type and macro definitions across all EIP93 core headers because this file touches nearly every shared structure.
- Functional validation depends on multiple algorithm classes: skcipher and AEAD requests exercise DMA, SG, and IV handling, while HMAC/AEAD setup also exercises the internal hash-transform dependency.
