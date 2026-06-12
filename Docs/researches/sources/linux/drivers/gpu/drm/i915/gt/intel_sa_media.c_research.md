# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_sa_media.c

## Purpose
`intel_sa_media.c` sets up a standalone media GT object that shares the primary GT MMIO mapping. It prepares the media GT's uncore, IRQ lock, common GT state, physical address, and quick lookup pointer.

## Important APIs/data structures
- `intel_sa_mediagt_setup(struct intel_gt *gt, phys_addr_t phys_addr, u32 gsi_offset)` is the only function in the file.
- It allocates a new `struct intel_uncore` with `drmm_kzalloc()`.
- It initializes `uncore->gsi_offset`, `gt->irq_lock`, `gt->uncore`, `gt->phys_addr`, and `i915->media_gt`.

## Control flow
The setup function allocates an uncore object managed by DRM lifetime. It copies the primary GT IRQ lock, calls `intel_gt_common_init_early()`, initializes uncore early state for the media GT, reuses the primary uncore MMIO register mapping, assigns the media uncore and physical address to the GT, warns if a media GT already exists, caches `i915->media_gt`, and returns success.

## Dependencies
The file depends on DRM managed allocation/printing, `i915_drv.h`, `gt/intel_gt.h`, and `gt/intel_sa_media.h`. It uses `intel_uncore_regs()` and `intel_uncore_init_early()` from uncore code, but only through visible calls here.

## Integration points
The function is used by platform bring-up code that discovers a standalone media GT. It integrates the media GT with shared MMIO, primary GT IRQ locking, common GT initialization, and the `drm_i915_private::media_gt` shortcut.

## Risks
The code assumes current platforms have only one media GT and warns if `i915->media_gt` is already populated. It also assumes the primary uncore register mapping is available; a missing mapping returns `-EIO`. Since the media GT shares the primary MMIO mapping, incorrect `gsi_offset` or physical address would misaddress media GT registers.

## Test/build signals
There is no direct selftest include. Build coverage comes from standalone media GT platform code. Runtime warnings use `drm_WARN_ON()` for missing primary MMIO mapping and duplicate media GT setup.
