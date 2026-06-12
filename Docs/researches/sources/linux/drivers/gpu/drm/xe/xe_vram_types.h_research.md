# Research: sources/linux/drivers/gpu/drm/xe/xe_vram_types.h

## Purpose
`xe_vram_types.h` defines the Xe VRAM region structure shared by probing, memory management, and optional device-pagemap integration.

## Important APIs/data structures
- `struct xe_vram_region` stores the owning `xe_device`, unique region id, CPU-visible IO start/size, device physical base, usable size excluding reserved memory, actual physical size including reserved memory, BAR mapping pointer, TTM VRAM manager, placement id, and optional pagemap/migrate fields.
- Includes `xe_ttm_vram_mgr_types.h` and conditionally includes DRM pagemap support under `CONFIG_DRM_XE_PAGEMAP`.

## Control flow
- No functions are implemented. Fields are populated by `xe_vram.c` and consumed by TTM/BO placement and optional pagemap migration code.

## Dependencies
- Depends on Linux resource size types via included users, Xe TTM VRAM manager types, and optional DRM pagemap types.
- Forward declares `struct xe_device` and `struct xe_migrate`.

## Integration points
- Used by device-level aggregate VRAM and per-tile VRAM memory descriptors.
- Optional `migrate` and `dpagemap_cache` connect VRAM regions to SVM/device-private page migration.

## Risks
- `io_size` may be smaller than `usable_size` on small-BAR devices; callers must not assume all VRAM is CPU visible.
- `usable_size` and `actual_physical_size` intentionally differ when stolen/reserved memory is present.
- Optional pagemap fields require conditional compilation awareness.

## Test/build signals
- Header compiles with or without `CONFIG_DRM_XE_PAGEMAP`.
- Structure comments are the primary source of field semantics for tests and reviewers.
