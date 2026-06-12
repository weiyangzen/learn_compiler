# Research: sources/linux/drivers/gpu/drm/radeon/radeon_gart.c

## Purpose
`radeon_gart.c` manages the common internal GART page table for Radeon GPUs. It allocates the GART table in system RAM or VRAM depending on ASIC requirements, pins/maps VRAM tables, tracks CPU pages and GPU page entries, binds and unbinds system pages into the GPU aperture, initializes dummy-page coverage, and tears down GART bookkeeping.

## Important APIs and Data Structures
- `radeon_gart_table_ram_alloc/free()` allocate and release coherent system memory for older internal GART page tables.
- `radeon_gart_table_vram_alloc/pin/unpin/free()` allocate, pin, CPU-map, restore, unpin, and release VRAM-resident GART tables.
- `radeon_gart_bind()` and `radeon_gart_unbind()` update GART mappings and flush the GPU TLB when the table is mapped.
- `radeon_gart_init()` allocates dummy-page state, computes CPU/GPU page counts, allocates `rdev->gart.pages` and `rdev->gart.pages_entry`, and initializes all entries to the dummy page.
- `radeon_gart_fini()` unbinds mappings, frees arrays, and releases the dummy page.

## Control Flow
Initialization verifies that host `PAGE_SIZE` is at least the Radeon GPU page size, creates the dummy page, derives `num_cpu_pages` and `num_gpu_pages` from `mc.gtt_size`, allocates page tracking arrays, and fills every GPU page entry with the dummy page entry. RAM table allocation uses `dma_alloc_coherent()` and, on selected x86 IGP families, marks the memory uncached. VRAM table pinning reserves and pins the BO, maps it for CPU updates, records the GPU table address, replays all cached page entries into the hardware table, issues a memory barrier, and flushes the GART TLB.

Bind converts a byte aperture offset to GPU-page and CPU-page indices, stores each backing page, derives per-GPU-page entries from DMA addresses plus flags, mirrors them into the live table if mapped, and flushes. Unbind replaces mapped pages with the dummy page entry and flushes when a live table exists.

## Dependencies
The file depends on Linux PCI DMA APIs, `vmalloc`/`vcalloc`, x86 `set_memory_uc/wb` for selected IGPs, and Radeon BO allocation/pin/map helpers. ASIC-specific callbacks provide `radeon_gart_set_page()`, `radeon_gart_get_page_entry()`, and `radeon_gart_tlb_flush()`. Dummy page helpers are implemented in `radeon_device.c`.

## Integration Points
GEM/TTM and command submission use the GART aperture for system-memory BOs and migrations. `radeon_device.c` establishes `mc.gtt_size`, DMA masks, and dummy page setup. ASIC init code chooses whether the table lives in RAM or VRAM and sets `rdev->gart.ready` after hardware programming. Suspend/resume can unpin and later repin VRAM GART tables, relying on cached `pages_entry` replay.

## Risks
Calling bind/unbind before `gart.ready` triggers warnings and fails or returns early. Incorrect offset/page-count calculations can corrupt adjacent GART entries. VRAM table unpinning drops `gart.ptr`, so updates are cached only in `pages_entry` until repin; missing replay would lose mappings. TLB flush and memory barriers are required after live updates. x86 cache attribute changes must be balanced on free.

## Test and Build Signals
Build should cover `CONFIG_X86` and non-x86 paths. Runtime signals include GART page count logs, successful BO placement in GTT, no warnings about uninitialized GART binding, correct resume after VRAM table repin, and stable DMA/GTT workloads under memory pressure.
