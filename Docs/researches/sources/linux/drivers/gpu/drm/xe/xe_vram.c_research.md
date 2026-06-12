# Research: sources/linux/drivers/gpu/drm/xe/xe_vram.c

## Purpose
`xe_vram.c` probes and describes local memory/VRAM for discrete Xe devices. It maps the LMEM PCI BAR, derives per-tile and aggregate VRAM regions, accounts for reserved stolen/GSM/flat-CCS areas, and exposes accessors for region geometry.

## Important APIs/data structures
- Public APIs are `xe_vram_probe()`, `xe_vram_region_alloc()`, and accessors for IO start/size, DPA base, usable size, and actual physical size.
- `struct xe_vram_region` is populated with `io_start`, `io_size`, `dpa_base`, `mapping`, `usable_size`, `actual_physical_size`, placement, and optional migrate pointer.
- Internal helpers include `resource_is_valid()`, `determine_lmem_bar_size()`, `get_flat_ccs_offset()`, `tile_vram_size()`, `vram_region_init()`, and `vram_fini()`.

## Control flow
- `xe_vram_probe()` returns immediately on non-dGPU devices.
- It validates the LMEM PCI BAR, records CPU-visible IO range, maps it write-combined, then iterates tiles.
- Each tile size is read either from SR-IOV VF tile state, DG1 BAR length, or tile MMIO range registers. Reserved memory is subtracted using flat CCS base or GSMBASE.
- `vram_region_init()` initializes each tile region with BAR-relative mapping and caps CPU-visible IO size by remaining BAR space, then initializes the aggregate `xe->mem.vram` region.
- A devm cleanup action clears stored mapping pointers on teardown.

## Dependencies
- Uses PCI resources, DRM managed allocation/logging, MMIO register reads, force-wake, GT MCR reads, SR-IOV VF tile memory helpers, TTM VRAM manager types, tile/device helpers, and VRAM register definitions.
- Flat CCS offset calculation depends on graphics version and registers such as MIRROR_FUSE3, flat CCS base ranges, and GSMBASE.

## Integration points
- Called during device memory initialization before TTM VRAM managers and memory region reporting rely on VRAM geometry.
- Region accessors are used by BO placement, memory managers, debug/reporting, and tests.
- `xe_vram_region_alloc()` is used when constructing device/tile memory region objects.

## Risks
- BAR validity and small-BAR handling are critical; zero CPU-visible VRAM for a tile aborts probing.
- Flat CCS offset math is platform-specific and asserts no hole between CCS and GSM.
- Multi-tile offset and remaining IO-size accounting must match hardware BAR layout.
- SR-IOV VF memory sizing uses a separate source and could diverge from PF/native assumptions.

## Test/build signals
- `xe_vram_region_actual_physical_size()` is exported for KUnit.
- `drm_info` logs visible VRAM, small BAR, DPA ranges, and resource-size mismatches.
- Build behavior changes with `CONFIG_DRM_XE_PAGEMAP` for the migrate pointer.
