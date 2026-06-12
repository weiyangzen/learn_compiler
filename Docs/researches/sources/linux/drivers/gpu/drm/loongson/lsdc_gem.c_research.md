# Research: sources/linux/drivers/gpu/drm/loongson/lsdc_gem.c

## Purpose
Implements GEM object operations on top of the Loongson TTM BO layer, including dumb buffer creation, PRIME import/export helpers, vmap/vunmap, mmap, object tracking, and debugfs BO listing.

## Important APIs/Data Structures
Key APIs are `lsdc_gem_object_create()`, `lsdc_prime_import_sg_table()`, `lsdc_dumb_create()`, `lsdc_gem_init()`, and `lsdc_show_buffer_object()`. Static `lsdc_gem_object_funcs` wires free, export, pin/unpin, sg-table, vmap, vunmap, and mmap callbacks.

## Control Flow
Object creation delegates to `lsdc_bo_create()`, clears non-imported BOs, assigns GEM funcs, and appends BOs to the driver's object list. Dumb create computes aligned pitch/size, limits single BO size to half VRAM, creates a VRAM object, and returns a GEM handle. PRIME import creates a GTT-backed object from an sg table under the DMA reservation lock.

## Dependencies
Depends on DRM GEM/PRIME/dumb buffer helpers, DMA reservation, TTM BO conversion helpers, and local `lsdc_ttm` BO APIs.

## Integration Points
Used by `lsdc_drv.c` as DRM driver callbacks for dumb creation and PRIME import, by plane prepare paths through GEM-to-BO conversion, and by debugfs for BO reporting.

## Risks
Tracked BOs are added to the list but removal is not visible in this file, so lifetime depends on TTM/free paths elsewhere. Vmap pins BOs and uses a vmap count; mismatched vunmap would leak pins. `kerenl` is misspelled in the API but consistently used as a parameter name.

## Test/Build Signals
Build signal is successful linkage with TTM helpers. Runtime signals include dumb buffer allocation, PRIME import/export, successful mmap/vmap, and `bos` debugfs listing with pinned sizes.
