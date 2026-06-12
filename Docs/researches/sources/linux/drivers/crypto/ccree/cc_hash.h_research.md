# Research: sources/linux/drivers/crypto/ccree/cc_hash.h

## Purpose
This header defines the hash-layer request context layout and the public SRAM/allocation helpers exposed by the CryptoCell hash driver. It is the contract between `cc_hash.c` and the rest of the driver for per-request buffering, exported-state sizing, and access to SRAM-resident digest constants.

## Important APIs/Data Structures
- `struct aeshash_state`: imported state shape used for XCBC/CMAC-compatible state sizing.
- `struct ahash_req_ctx`: central per-request structure containing two staging buffers, digest/result/opad buffers, digest-length encoding storage, async request context, SG and MLLI metadata, and DMA addresses for all request-local buffers.
- Inline helpers `cc_hash_buf_cnt`, `cc_hash_buf`, `cc_next_buf_cnt`, `cc_next_buf` expose the active and alternate staging buffers without duplicating XOR-on-index logic.
- Public functions:
  - `cc_hash_alloc`
  - `cc_init_hash_sram`
  - `cc_hash_free`
  - `cc_digest_len_addr`
  - `cc_larval_digest_addr`
- Constants shape the implementation: `HASH_MAX_LEN_SIZE`, `CC_MAX_HASH_DIGEST_SIZE`, `CC_MAX_HASH_BLCK_SIZE`, XCBC key offsets, and `CC_EXPORT_MAGIC`.

## Control Flow
- Callers allocate and register the hash subsystem through `cc_hash_alloc`, which later makes `cc_digest_len_addr` and `cc_larval_digest_addr` meaningful by reserving SRAM and populating it.
- Request handlers in `cc_hash.c` use `struct ahash_req_ctx` as mutable state across init, update, final, export, and import operations.
- Buffer-manager code populates the SG and MLLI members in `struct ahash_req_ctx`, after which descriptor builders consume the same fields through the inline accessors.

## Dependencies
- Includes `cc_buffer_mgr.h` for `async_gen_req_ctx`, DMA buffer-type enums, and `mlli_params`.
- Depends on crypto constants such as `SHA512_DIGEST_SIZE`, `SHA512_BLOCK_SIZE`, and `AES_BLOCK_SIZE` from headers included upstream before this file.

## Integration Points
- `cc_hash.c` is the direct implementation consumer.
- The Linux crypto API observes the `statesize` derived from these constants through the algorithm templates in `cc_hash.c`.
- Buffer manager and request manager logic rely on the DMA and SG members embedded here.

## Risks
- `struct ahash_req_ctx` is performance- and ABI-sensitive inside the driver: field drift can break DMA assumptions, export/import layout, or cacheline behavior.
- `HASH_MAX_LEN_SIZE` is fixed to the 712-style length storage size; code that assumes a shorter form must still respect this maximum buffer space.
- The `CC_EXPORT_MAGIC` contract is local to this driver. Changing it or the implicit serialized layout without coordinating import/export code would break state restore.

## Test/Build Signals
- Build signal is compile-time: any mismatch between this header and `cc_hash.c` or `cc_buffer_mgr.h` should surface immediately.
- Runtime signal comes from successful request-state serialization/deserialization and correct multi-update hashing where the alternating buffers and MLLI metadata are exercised.
- XCBC/CMAC state-size coverage is implied by successful `export`/`import` and resume of MAC operations.
