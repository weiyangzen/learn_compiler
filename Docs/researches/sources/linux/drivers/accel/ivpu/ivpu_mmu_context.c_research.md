# Research: sources/linux/drivers/accel/ivpu/ivpu_mmu_context.c

## Purpose
`ivpu_mmu_context.c` implements per-context GPU-style virtual memory for IVPU. It allocates and frees four-level page tables, maps and unmaps scatter-gather buffers into a context address space, marks ranges read-only, and manages address-range allocation through `drm_mm`.

## Important APIs/data structures
- `struct ivpu_mmu_context` and `struct ivpu_mmu_pgtable` from `ivpu_mmu_context.h`.
- Public APIs: `ivpu_mmu_context_init()`, `ivpu_mmu_context_fini()`, `ivpu_mmu_global_context_init()`, `ivpu_mmu_global_context_fini()`, `ivpu_mmu_reserved_context_init()`, `ivpu_mmu_reserved_context_fini()`.
- Mapping APIs: `ivpu_mmu_context_map_sgt()`, `ivpu_mmu_context_unmap_sgt()`, `ivpu_mmu_context_set_pages_ro()`.
- VA allocator APIs: `ivpu_mmu_context_insert_node()` and `ivpu_mmu_context_remove_node()`.
- Internal page-table helpers lazily allocate PGD/PUD/PMD/PTE pages and maintain parallel pointer arrays for later teardown.

## Control flow
- Context initialization sets up a mutex, derives the valid VA span from hardware ranges, initializes `drm_mm`, and records the SSID/context ID.
- Mapping walks the scatter-gather list, validates alignment and total size, derives PTE protection bits, lazily allocates missing page-table levels, writes PTEs, installs the context descriptor on first use, flushes writes, and invalidates the TLB.
- If contiguous 64K mappings are enabled and alignment allows it, `ivpu_mmu_context_map_pages()` emits 16-page groups with the contiguous bit set; otherwise it falls back to 4K mappings.
- Read-only conversion may split existing contiguous 64K mappings at unaligned boundaries, sets the RO bit per page, flushes page-table writes, and invalidates the TLB.
- Unmapping clears PTEs to an invalid dummy address and issues a TLB invalidation after the page-table writes are flushed.

## Dependencies
- Low-level MMU descriptor/TLB functions from `ivpu_mmu.h`.
- Hardware VA ranges from `ivpu_hw.h` via `vdev->hw->ranges`.
- DRM helpers: `drm_mm`, `drm_cache`, and warning macros.
- DMA and memory attribute helpers: `dma_map_page()`, `vmap()`, `set_pages_array_wc()`, `set_pages_array_wb()`.

## Integration points
- BO mapping code elsewhere in the driver uses these APIs to reserve VA space and bind scatter-gather memory into a context.
- `ivpu_job.c` indirectly depends on this file because command buffers and preemption buffers must already be resident/mapped when submitted.
- Reserved/global contexts are special-purpose address spaces used during firmware/runtime setup and MMU fault handling.

## Risks
- The implementation maintains both real page-table pages and shadow pointer arrays. Partial-allocation failure paths must keep those structures consistent.
- RO conversion intentionally mutates contiguous mappings in place; mistakes around split boundaries could leave unexpected permissions on neighboring pages.
- `map_sgt()` trusts `sg_dma_address(sg) - sg->offset` and `sg_dma_len(sg) + sg->offset`; malformed scatterlists would break assumptions quickly.
- TLB invalidation errors are logged but mapping functions often return success after local page-table changes are already made, leaving potential coherence ambiguity until recovery.

## Test/build signals
- Build signal: this file is sensitive to DRM MM APIs, DMA mapping APIs, and page attribute helpers.
- Good validation targets are: 4K and 64K-contiguous mappings, RO transitions on sub-64K ranges, scatter-gather size mismatch rejection, first-map context-descriptor installation, and teardown of reserved/global contexts.
