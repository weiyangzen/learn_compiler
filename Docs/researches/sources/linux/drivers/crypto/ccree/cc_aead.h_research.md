# Research: sources/linux/drivers/crypto/ccree/cc_aead.h

## Purpose
This header defines AEAD-specific constants, CCM/GCM layout offsets, per-request state, and the external allocation API for the CryptoCell AEAD implementation.

## Important APIs/Data Structures
- Macro set for tag and config sizes: `ICV_CMP_SIZE`, `CCM_CONFIG_BUF_SIZE`, `MAX_MAC_SIZE`, and GCM/CCM offset constants.
- `enum aead_ccm_header_size`: identifies encoded associated-data header lengths for CCM and uses `ccm_header_size_null` as a sentinel.
- `struct aead_req_ctx`: the core per-request state shared between `cc_aead.c` and `cc_buffer_mgr.c`.
  - Holds DMA-visible scratch buffers such as `mac_buf`, `ctr_iv`, `gcm_iv_inc1`, `gcm_iv_inc2`, `hkey`, `gcm_len_block`, and `ccm_config`.
  - Tracks mapped DMA addresses for those buffers and for the ICV.
  - Embeds `struct async_gen_req_ctx`, three `struct cc_mlli` instances, scatterlist cursors, offsets, MLLI parameters, tag/auth bookkeeping, and GCM/CCM mode flags.
- `cc_aead_alloc()` / `cc_aead_free()`: exported lifecycle hooks used by the driver.

## Control Flow
- The header itself does not execute logic, but `struct aead_req_ctx` defines the state machine boundary for AEAD requests.
- `cc_aead.c` fills the mode, IV, authsize, and auxiliary block fields before DMA mapping.
- `cc_buffer_mgr.c` populates scatterlist mappings, MLLI state, and fragmented ICV bookkeeping using the same structure.
- Completion paths use `backup_iv`, `backup_mac`, `icv_dma_addr`, and `icv_virt_addr` to restore caller-visible state and verify or copy tags.

## Dependencies
- Includes `<crypto/ctr.h>` for CTR RFC3686 constants used by AEAD code.
- Depends on types defined in `cc_driver.h` and `cc_buffer_mgr.h`, especially `struct async_gen_req_ctx`, `struct cc_mlli`, `struct mlli_params`, DMA-buffer enums, and cipher-mode enums.

## Integration Points
- This is the contract between AEAD request construction in `cc_aead.c` and DMA preparation in `cc_buffer_mgr.c`.
- The layout of `struct aead_req_ctx` is effectively part of the request-size ABI because `cc_aead_init()` uses `crypto_aead_set_reqsize_dma()` with `sizeof(struct aead_req_ctx)`.
- CCM/GCM constants here drive request rewriting for RFC4309, RFC4106, and RFC4543 variants.

## Risks
- Many fields are dual-use across modes; stale values would be dangerous if callers failed to zero the request context before reuse.
- The cacheline-aligned scratch buffers are performance- and coherency-sensitive; reordering fields could break assumptions in mapping and completion code.
- Several sentinel and offset values are protocol critical. Changing them without matching descriptor logic would silently corrupt tag generation or verification.

## Test/Build Signals
- Build signal: compile-time references from both `cc_aead.c` and `cc_buffer_mgr.c` ensure the structure layout remains in sync.
- Runtime signal: fields such as `plaintext_authenticate_only`, `is_single_pass`, and `is_icv_fragmented` are explicit mode flags that surface important path choices in debug logs.

