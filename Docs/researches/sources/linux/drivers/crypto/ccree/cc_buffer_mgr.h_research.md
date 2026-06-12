# Research: sources/linux/drivers/crypto/ccree/cc_buffer_mgr.h

## Purpose
This header declares the buffer-management interface used by cipher, AEAD, and hash request paths and defines the small data structures that describe MLLI-backed DMA state.

## Important APIs/Data Structures
- `enum cc_req_dma_buf_type`: distinguishes unmapped, direct DMA (`CC_DMA_BUF_DLLI`), and MLLI-backed DMA (`CC_DMA_BUF_MLLI`) request layouts.
- `enum cc_sg_cpy_direct`: direction selector for scatterlist copy helpers.
- `struct cc_mlli`: records SRAM address, number of mapped SG entries, original SG nents, and emitted MLLI entry count.
- `struct mlli_params`: owns the DMA-pool allocation backing an MLLI table.
- Mapping lifecycle APIs:
  - `cc_map_cipher_request()` / `cc_unmap_cipher_request()`
  - `cc_map_aead_request()` / `cc_unmap_aead_request()`
  - `cc_map_hash_request_update()` / `cc_map_hash_request_final()` / `cc_unmap_hash_request()`
- Utility API: `cc_copy_sg_portion()`.

## Control Flow
- This header defines the contracts that request handlers in `cc_cipher.c`, `cc_aead.c`, and the hash subsystem follow.
- Request code fills mode-specific context first, then calls the appropriate `cc_map_*()` helper before descriptor creation.
- Completion callbacks and error paths must call the paired `cc_unmap_*()` helper to release SG mappings and DMA-pool allocations.

## Dependencies
- Includes `cc_driver.h` so callers can pass `struct cc_drvdata` and share basic driver types.
- Expects request-context structures from cipher, AEAD, and hash code to embed `struct mlli_params` and related fields.

## Integration Points
- This header is the narrow DMA abstraction for the ccree crypto engines.
- `cc_aead.h` and `cc_cipher.h` both embed `struct mlli_params` and refer to `enum cc_req_dma_buf_type`, tying request-context layout directly to this API.

## Risks
- The type contracts are low level; mismatched interpretation of `mapped_nents`, `nents`, or `mlli_nents` across subsystems would corrupt hardware descriptors.
- Any future request-context change must preserve these types or update all users in lockstep.

## Test/Build Signals
- Build signal: the exported symbols force consistency between this header and the mapping implementation in `cc_buffer_mgr.c`.
- Runtime signal: `enum cc_req_dma_buf_type` values are surfaced in debug logging, making them part of the operator-facing tracing vocabulary.

