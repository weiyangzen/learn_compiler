# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_page_dirty.c

## Purpose
Tracks dirty pages in vmwgfx buffer objects so guest-backed resources can synchronize CPU writes back to virtual GPU resources. It switches between page-table dirty-bit scanning and write-protect/mkwrite tracking based on write density.

## Important APIs/data structures
The main structure is `vmw_bo_dirty`, with a refcount, dirty bitmap, start/end bounds, current method, and method-change counter. Public functions include `vmw_bo_is_dirty()`, `vmw_bo_dirty_scan()`, `vmw_bo_dirty_unmap()`, `vmw_bo_dirty_add()`, `vmw_bo_dirty_release()`, `vmw_bo_dirty_transfer_to_res()`, `vmw_bo_dirty_clear()`, `vmw_bo_dirty_clear_res()`, `vmw_bo_vm_mkwrite()`, and `vmw_bo_vm_fault()`.

## Control flow
Dirty tracking starts with `vmw_bo_dirty_add()`, choosing page-table scanning for small BOs or mkwrite tracking for larger mappings. Scans record and clear hardware dirty bits or re-write-protect mkwrite ranges, switching methods after repeated triggers. Fault handling cleans resources before prefaulting and records write faults into the bitmap. Transfer moves dirty ranges from a BO to a resource's dirty tracker and clears transferred bits.

## Dependencies
Depends on vmwgfx BO/resource helpers, DRM VMA nodes, TTM BO VM helpers, Linux shared-mapping dirty helpers, bitmaps, krefs, and dma-resv locking.

## Integration points
Resource validation and eviction use this to decide when backing MOB contents must be uploaded or cleaned. VM fault and mkwrite hooks integrate with user mappings of vmwgfx BOs.

## Risks
Range math is page-index based and easy to get wrong; in `vmw_bo_vm_fault()`, the clean call passes `page_offset + PAGE_SIZE`, which appears inconsistent with other page-index ranges that use `page_offset + 1`. Method switching depends on heuristic thresholds and may affect performance under sparse versus dense writes.

## Test/build signals
Build coverage is the vmwgfx module. Runtime signals include correct CPU-write propagation to guest-backed resources, no SIGBUS on valid mapped pages, no stale resource contents after dirty transfer, and stable behavior under sparse and dense mmap writes.
