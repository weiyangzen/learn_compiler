# Research: sources/linux/drivers/xen/grant-table.c

## Purpose
This file implements Xen grant-table management: allocating grant references, granting and ending foreign access, mapping/unmapping foreign grants, handling grant-table versions, allocating grant-suitable pages, DMA-capable grant pages, and suspend/resume setup.

## Important APIs and Data Structures
The grant-reference allocator uses `gnttab_list`, `gnttab_free_head`, `gnttab_free_count`, `gnttab_last_free`, `gnttab_free_tail_ptr`, and `gnttab_free_bitmap`. `struct gnttab_ops` abstracts v1/v2 grant-table layouts. Public APIs include `gnttab_grant_foreign_access*()`, `gnttab_end_foreign_access*()`, grant-reference allocation/free helpers, free callbacks, auto-xlat frame setup/free, page cache helpers, `gnttab_map_refs()`, `gnttab_unmap_refs()`, async/sync unmap, batch map/copy, and `gnttab_init()`.

## Control Flow
Initialization selects v1 or v2 layout, allocates free-list storage and bitmap, maps the initial grant table, and seeds free references after reserved entries. Allocation removes refs from the free list, expanding the table if needed; sequential allocation can rebuild the free list to find consecutive refs. Granting writes domid/frame/flags with required barriers. Ending access checks active read/write status and either frees immediately or defers through a timer. Mapping/unmapping foreign refs calls Xen grant-table hypercalls and updates foreign page state.

## Dependencies
The file depends on Xen grant-table, memory, page, balloon, hvc-console, swiotlb, and hypercall interfaces; architecture grant-table map/unmap hooks; Linux bitmap, timers, workqueues, completions, VM/page APIs, and optional DMA mapping support.

## Integration Points
`gntdev`, `gntalloc`, `grant-dma-ops`, `gntdev-dmabuf`, and `platform-pci` all use this layer. `manage.c` calls suspend/resume helpers when hibernate callbacks are enabled. Auto-translated HVM guests use `gnttab_setup_auto_xlat_frames()` before `gnttab_init()`.

## Risks
Grant references cannot always be revoked immediately; deferred entries can accumulate or leak if allocation for tracking fails. Version selection must match address width and hypervisor support. Consecutive-ref allocation depends on correct bitmap/list synchronization. Async unmap waits for page reference counts, so long-held page refs delay cleanup. The source subset shows duplicated braces/assignments in a few areas, which is a build-risk signal if present in the actual file.

## Test and Build Signals
Build signals include architecture grant-table hooks and optional `CONFIG_XEN_GRANT_DMA_ALLOC`. Runtime signals include `Grant table initialized`, correct v1/v2 layout logging, successful grant alloc/free under pressure, no max-grant-frame warnings except at expected limits, map/unmap/copy statuses of `GNTST_okay`, deferred grant cleanup draining over time, and suspend/resume restoring grant-table mappings.
