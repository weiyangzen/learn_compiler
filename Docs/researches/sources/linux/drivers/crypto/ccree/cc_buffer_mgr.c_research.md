# Research: sources/linux/drivers/crypto/ccree/cc_buffer_mgr.c

## Purpose
This file is the DMA/scatterlist preparation layer for CryptoCell requests. It maps cipher, AEAD, and hash inputs into either direct linked-list entries (DLLI) or memory-linked list interface (MLLI) tables, allocates DMA-pool storage for those tables, and tears all mappings down on completion or failure.

## Important APIs/Data Structures
- `struct buffer_array`: temporary builder structure that collects scatterlist segments, offsets, lengths, and per-subtable MLLI counters before table emission.
- `struct cc_mlli` and `struct mlli_params` from `cc_buffer_mgr.h`: persistent request-facing view of SRAM address, mapped entries, and DMA-pool allocation.
- `cc_map_cipher_request()` / `cc_unmap_cipher_request()`: cipher request mapping lifecycle.
- `cc_map_aead_request()` / `cc_unmap_aead_request()`: AEAD mapping lifecycle, including CCM/GCM scratch buffers and ICV handling.
- `cc_map_hash_request_update()` / `cc_map_hash_request_final()` / `cc_unmap_hash_request()`: hash streaming/finalization mapping helpers.
- `cc_copy_sg_portion()`: scatterlist byte-range copy helper used for MAC backup/copyback.
- Internal MLLI builders: `cc_render_buff_to_mlli()`, `cc_render_sg_to_mlli()`, and `cc_generate_mlli()`.

## Control Flow
- Generic scatterlist mapping starts with `cc_map_sg()`, which counts participating SG entries, validates against hardware limits, and calls `dma_map_sg()`.
- When a direct SG is insufficient, `cc_generate_mlli()` allocates a DMA-pool buffer, walks each buffered region, and emits 64 KiB-bounded MLLI entries via `cc_render_buff_to_mlli()`.
- Cipher flow is straightforward: map IV and src/dst SGs, choose DLLI or MLLI based on mapped-nent counts, optionally allocate an MLLI table, then unmap everything in `cc_unmap_cipher_request()`.
- AEAD flow is more specialized:
  - Map `mac_buf` first, then optional CCM and GCM auxiliary buffers.
  - Map the source SG for assoc + data (+ tag for in-place encrypt), then derive single-pass or double-pass MLLI table composition through `cc_aead_chain_assoc()`, `cc_aead_chain_iv()`, and `cc_aead_chain_data()`.
  - Determine whether the ICV is contiguous or fragmented; if fragmented, back it up for decrypt compare or route encrypt output into `mac_buf` for later copyback.
  - If any AEAD path uses MLLI, generate the table and then assign SRAM offsets in `cc_update_aead_mlli_nents()`.
- Hash update/final paths combine any buffered residue with new SG input and either map a single DLLI SG or synthesize an MLLI table, toggling the double-buffer index on success.
- All error exits funnel into the matching unmap function, which frees DMA-pool allocations and unmaps SGs/scratch buffers conditionally.

## Dependencies
- Depends on `cc_aead.h`, `cc_cipher.h`, and `cc_hash.h` request-context layouts.
- Uses `cc_driver.h` for driver state, SRAM base addresses, GFP policy, and hardware limits such as `MAX_MLLI_BUFF_SIZE`.
- Uses `cc_lli_defs.h` to encode low-level MLLI entries.
- Heavily relies on Linux DMA and scatterlist APIs from `<linux/dma-mapping.h>`, `<linux/dmapool.h>`, and `<crypto/scatterwalk.h>`.

## Integration Points
- Called by `cc_cipher.c` and `cc_aead.c` immediately before descriptor submission and immediately after completion/failure.
- Consumes driver-owned `drvdata->mlli_buffs_pool` and `drvdata->mlli_sram_addr`, which are created in `cc_driver.c`.
- AEAD support assumes the request layout from `cc_aead.h`, especially CCM/GCM scratch buffers and tag bookkeeping fields.
- Hash mapping paths are shared with another subsystem through `cc_hash.h`, showing this file is the common DMA backend for the ccree crypto families.

## Risks
- MLLI construction is constraint-heavy: entry count limits, 64 KiB chunking, and SRAM offset ordering must all match hardware expectations.
- AEAD ICV handling is subtle for fragmented tags, in-place decrypt, and coherent platforms. Bugs here could produce false authentication failures or leak stale tags.
- `cc_aead_chain_iv()` always duplicates and maps the IV buffer; if failure cleanup missed it, the leak would persist until request teardown.
- The file mixes direct scatterlist cursor arithmetic with mapped SG lengths and auth/tag adjustments; off-by-one or incorrect skip calculations would be hard to diagnose.

## Test/Build Signals
- Build signal: this file exports all mapping/unmapping entry points declared in `cc_buffer_mgr.h`.
- Runtime signal: dense `dev_dbg()` instrumentation logs buffer type choices, MLLI sizes, mapped addresses, and unmap operations.
- Failure signal: returns `-ENOMEM` for DMA-map and pool-allocation failures and emits explicit fragment-limit errors when SG geometry exceeds hardware capabilities.

