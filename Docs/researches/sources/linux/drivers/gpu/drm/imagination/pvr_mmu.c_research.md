# Research: sources/linux/drivers/gpu/drm/imagination/pvr_mmu.c

## Purpose

This file implements the PowerVR DRM driver's GPU MMU page-table manager. It owns MMU cache flush requests, allocation and DMA mapping of page-table backing pages, raw Rogue MMU entry encoding, mirrored L2/L1/L0 page-table objects, MMU context lifetime, and map/unmap operations over scatter-gather memory.

## Important APIs/Data Structures

- Public entry points are `pvr_mmu_flush_request_all()`, `pvr_mmu_flush_exec()`, `pvr_mmu_context_create()`, `pvr_mmu_context_destroy()`, `pvr_mmu_get_root_table_dma_addr()`, `pvr_mmu_op_context_create()`, `pvr_mmu_op_context_destroy()`, `pvr_mmu_map()`, and `pvr_mmu_unmap()`.
- `struct pvr_mmu_backing_page` wraps a zeroed page, its CPU `vmap()` address, DMA address, raw `struct page`, and owning `struct pvr_device`.
- Raw entry types `pvr_page_table_l2_entry_raw`, `pvr_page_table_l1_entry_raw`, and `pvr_page_table_l0_entry_raw` encode Rogue MMU valid, pending, base-address, page-size, protection, coherency, and cache-bypass fields.
- Mirror tables `struct pvr_page_table_l2`, `struct pvr_page_table_l1`, and `struct pvr_page_table_l0` track child table pointers, backing pages, parent links, parent indices, and `entry_count` refcount-like occupancy.
- `struct pvr_mmu_context` holds the device pointer and root L2 table. `struct pvr_mmu_op_context` holds map/unmap state, preallocated table lists, freed-table lists, current traversal indices, and the highest pending sync level.
- Device page sizing is compile-time selected from `PVR_DEVICE_PAGE_SIZE`, which is pegged to `PAGE_SIZE`; unsupported host page sizes fail compilation.

## Control Flow

- MMU flushes are accumulated in `pvr_dev->mmu_flush_cache_flags`. `pvr_mmu_flush_exec()` exchanges the accumulated flags, sends a `ROGUE_FWIF_KCCB_CMD_MMUCACHE` firmware command, waits for KCCB completion, and hard-resets or marks the device lost on unrecoverable firmware failure.
- Context creation allocates a zeroed `pvr_mmu_context`, initializes the L2 root backing page, and exposes the root DMA address to VM/firmware setup. Destruction only tears down the root table and the context object, so callers must unmap child tables first.
- Operation-context creation records the target scatter-gather table and offset, then preallocates enough L1 and L0 tables for the requested mapping range. These lists allow `pvr_mmu_map()` to avoid allocation failures after partial table insertion.
- Address traversal uses `pvr_page_table_l2_idx()`, `pvr_page_table_l1_idx()`, and `pvr_page_table_l0_idx()`. `pvr_mmu_op_context_set_curr_page()` and `pvr_mmu_op_context_next_page()` sync stale tables before loading or creating new table references.
- Mapping starts at `pvr_mmu_map()`, validates page alignment, creates page flags from BO flags, walks each DMA scatterlist entry, and inserts L0 page entries via `pvr_mmu_map_sgl()` and `pvr_page_create()`. On partial failure it restores the saved traversal pointer and unmaps the pages already inserted.
- Unmapping starts at `pvr_mmu_unmap()`, loads existing tables without creation, clears valid L0 entries, removes empty L0 and L1 tables from parents, queues removed tables for later free, and immediately flushes caches when the op context is destroyed.

## Dependencies

- Internal driver dependencies include `pvr_ccb.h`, `pvr_device.h`, `pvr_fw.h`, `pvr_gem.h`, `pvr_power.h`, `pvr_rogue_fwif.h`, and `pvr_rogue_mmu_defs.h`.
- Kernel APIs used include DRM device enter/exit, atomics, DMA mapping and sync, page allocation, `vmap()`/`vunmap()`, scatter-gather iteration, write memory barriers, kmemleak annotations, and size/bit macros.
- Firmware command submission depends on KCCB helpers and on `pvr_power_reset()`/`pvr_device_lost()` for recovery when MMU flush commands fail.
- Entry bit layouts are coupled to Rogue MMU definitions such as `ROGUE_MMUCTRL_*` field masks, shifts, entry sizes, and page-size constants.

## Integration Points

- VM code creates one `pvr_mmu_context` per VM context and uses `pvr_mmu_get_root_table_dma_addr()` when programming firmware-visible memory contexts.
- GEM/VM bind paths create `pvr_mmu_op_context` objects over pinned `sg_table` memory, call `pvr_mmu_map()` or `pvr_mmu_unmap()`, then destroy the op context to sync page tables and free temporary tables.
- Submit paths must call `pvr_mmu_flush_exec()` before running new GPU work if page-table modifications were requested. Unmap destruction forces a waited flush to avoid stale translations.
- Power/reset handling is part of the MMU reliability path: a failed firmware MMU cache command triggers a hard reset and can unplug the DRM device if recovery fails.

## Risks

- Page-table sync ordering is critical. Leaf-to-root DMA sync and cache flag escalation are required so the firmware/GPU never sees parent entries that point to stale child tables.
- The preallocation range calculation uses `sgt_offset + size` indices and must stay aligned with map bounds; off-by-one errors would overallocate benignly or underallocate dangerously.
- `pvr_mmu_context_create()` leaks the allocated context if L2 initialization fails because it returns `ERR_PTR(err)` without freeing `ctx`.
- The map path returns `err` after scatterlist iteration; if the scatterlist ends before `mapped_size >= size` without another error, the current code can return success with an incomplete mapping.
- Empty-table removal mutates parent/child links and free lists while the current-page cache is active. Callers must not reuse invalidated table pointers after removal.

## Test/Build Signals

- Build signals include the compile-time `static_assert()` checks for page size and raw entry/table sizes against Rogue MMU constants.
- Basic runtime signals are successful VM context creation, a nonzero root page-table DMA address, successful map/unmap operations, and MMU flush commands completing through KCCB.
- Error-path tests should cover duplicate mappings (`-EEXIST`), unaligned `sgt_offset`/size (`-EINVAL`), partial scatterlist map failures with cleanup, sparse unmaps, and KCCB flush failure recovery.
- Reset/loss behavior should be validated by forcing MMU flush command timeout or submission failure and confirming hard reset retry, waited flush semantics, and DRM unplug on unrecoverable failure.
