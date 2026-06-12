# Research: sources/linux/drivers/accel/habanalabs/common/memory.c

## Purpose
This file is the main memory-management implementation for the common Habanalabs driver. It handles device DRAM allocation/free, host-memory pinning and DMA mapping, device virtual address reservation and mapping, MMU map/unmap flows, mmap of hardware blocks and timestamp buffers, dma-buf export of device memory, and context/global VM initialization and teardown.

## Important APIs and data structures
`hl_mem_ioctl` is the public memory ioctl dispatcher. It implements alloc, free, map, unmap, hardware-block map, dma-buf export, and timestamp-buffer allocation operations.

DRAM allocation/free is built around `alloc_device_memory`, `free_device_memory`, and `struct hl_vm_phys_pg_pack`, with handles stored in `vm->phys_pg_pack_handles`.

Host-memory mapping uses `hl_pin_host_memory`, `hl_unpin_host_memory`, `dma_map_host_va`, `dma_unmap_host_va`, `init_phys_pg_pack_from_userptr`, and `struct hl_userptr`.

Virtual address space management is built around `struct hl_va_range`, free-range linked lists, `get_va_block`, `hl_reserve_va_block`, `hl_unreserve_va_block`, and `hl_get_va_range_type`.

MMU mapping/unmapping is implemented by `map_phys_pg_pack`, `unmap_phys_pg_pack`, `map_device_va`, and `unmap_device_va`, with active mappings tracked in `ctx->mem_hash` via `struct hl_vm_hash_node`.

DMA-BUF export support is implemented by `alloc_sgt_from_device_pages`, `hl_dmabuf_attach`, `hl_map_dmabuf`, `hl_unmap_dmabuf`, `export_dmabuf`, and `export_dmabuf_from_addr`, using `struct hl_dmabuf_priv`.

Timestamp-buffer support uses the generic mmap memory manager through `hl_ts_behavior`, `hl_ts_alloc_buf`, `hl_ts_mmap`, and `allocate_timestamps_buffers`.

VM lifecycle is handled by `hl_vm_ctx_init`, `hl_vm_ctx_fini`, `hl_vm_init`, and `hl_vm_fini`.

## Control flow
The user-visible entry point is `hl_mem_ioctl`. After verifying the device is operational, it switches on `args->in.op`:

- `HL_MEM_OP_ALLOC` allocates DRAM-backed device memory, unless the ASIC lacks virtual-memory-managed DRAM, in which case it only updates accounting.
- `HL_MEM_OP_FREE` releases a handle, again with a pure-accounting fallback for non-VM DRAM devices.
- `HL_MEM_OP_MAP` maps either a device-memory handle or a pinned host-memory region into device VA space.
- `HL_MEM_OP_UNMAP` tears down a mapping.
- `HL_MEM_OP_MAP_BLOCK` maps hardware block addresses into an mmap handle.
- `HL_MEM_OP_EXPORT_DMABUF_FD` exports a device-memory range as dma-buf.
- `HL_MEM_OP_TS_ALLOC` allocates mmap-managed timestamp buffers.

The device-memory allocation path chooses page size, allocates one or more DRAM pages from `gen_pool`, packages them into `hl_vm_phys_pg_pack`, inserts the pack into the idr, and updates per-context and global DRAM accounting.

The map path splits early:

- For userptrs, it pins host pages, DMA-maps the SG table, constructs a synthetic `phys_pg_pack`, chooses a host or host-huge VA range, and maps through the MMU.
- For device memory, it looks up the physical page pack by handle, checks sharing rules, chooses the DRAM VA range, and maps through the MMU.

After obtaining a free VA block, `map_device_va` performs `hl_mmu_map_page` for each physical page, invalidates MMU caches, optionally prefetches, adjusts for source offset, and inserts a hash node keyed by final device VA.

`unmap_device_va` reverses that flow: remove the hash node, reconstruct the physical-page description if needed, unmap every page, invalidate MMU caches when appropriate, return the VA block to the free list, decrement mapping counts, and release userptr backing resources if the source was host memory.

Context VM setup in `hl_vm_ctx_init` creates VA-range objects for host, huge-host, and DRAM address spaces, initializes MMU context state, and seeds each VA range with one free block covering its whole usable span. Teardown in `hl_vm_ctx_fini` forcibly unmaps leftover mappings, invalidates MMU caches once, reclaims orphaned physical page packs belonging to the context, and frees VA-range state.

Global VM setup in `hl_vm_init` creates the DRAM generic pool, initializes the idr and refcounting, and zeroes accounting; `hl_vm_fini` expects all contexts gone and releases the pool when the last page reference is dropped.

## Dependencies
This file depends on the Habanalabs MMU layer (`hl_mmu_ctx_init`, `hl_mmu_map_page`, `hl_mmu_unmap_page`, `hl_mmu_invalidate_cache_range`, `hl_mmu_prefetch_cache_range`, `hl_mmu_va_to_pa` elsewhere), on core device/context definitions, on debugfs hooks for userptr and mem-hash tracking, and on Linux memory-management APIs for page pinning, scatter-gather creation, vmalloc/vmap remapping, generic pools, and dma-buf export.

It also depends on ASIC properties for page sizes, address-space boundaries, DRAM BAR layout, huge-page support, reserved hint ranges, and whether DRAM supports virtual memory.

## Integration points
This file is the central integration point for user memory operations:

- `habanalabs_ioctl.c` reaches it through `hl_mem_ioctl`.
- `irq.c` and timestamp-registration code consume timestamp buffers allocated through `hl_ts_behavior`.
- The generic mmap buffer manager from `memory_mgr.c` is reused for timestamp buffer handles.
- HLDIO and dma-buf export both rely on VA-to-physical mapping information managed here.
- Debugfs hooks use the context mem-hash and userptr state maintained here.

## Risks
This is one of the highest-risk files in the subset because it combines user-controlled sizes/addresses with MMU programming, page pinning, DMA mapping, and reference-counted lifetime management.

The VA free-list allocator must preserve non-overlapping, mergeable ranges. Bugs in `get_va_block`, `add_va_block_locked`, or range-type selection would produce leaks, overlap, or impossible unmap failures.

`map_device_va` and `unmap_device_va` have many partially constructed states and unwind paths. Any refcount, mapping-count, or hash-node bookkeeping mistake would show up as leaks, stale mappings, or double unmaps.

The non-VM DRAM fallback mode relies entirely on user-reported allocation sizes for accounting, which the file itself notes cannot be validated.

DMA-BUF export is constrained to device memory ranges reachable through the PCI BAR and blocks unmap while exported through `export_cnt`; errors in that coordination would create importer-visible use-after-free risks.

## Test and build signals
Build signals are broad: the file imports the `DMA_BUF` namespace, expects MMU/general hardware headers, and ties together a large number of shared structs and helpers.

Runtime signals include explicit logs for allocation failures, invalid hints, missing handles, mapping/unmapping failures, page-pin failures, BAR-range export validation failures, and leaked mappings on context teardown.

Validation should cover:

- Device alloc/free and map/unmap.
- Host userptr map/unmap, including huge-page optimization cases.
- Timestamp buffer allocation and mmap.
- DMA-BUF export/import attach/map/unmap/release.
- Context teardown with intentionally leaked mappings to confirm forced cleanup.
