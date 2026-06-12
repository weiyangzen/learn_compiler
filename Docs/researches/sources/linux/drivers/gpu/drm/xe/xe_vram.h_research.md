# Research: sources/linux/drivers/gpu/drm/xe/xe_vram.h

## Purpose
`xe_vram.h` declares the internal API for probing and querying Xe VRAM regions.

## Important APIs/data structures
- Declares `xe_vram_probe()` and `xe_vram_region_alloc()`.
- Declares null-safe region accessors: `xe_vram_region_io_start()`, `xe_vram_region_io_size()`, `xe_vram_region_dpa_base()`, `xe_vram_region_usable_size()`, and `xe_vram_region_actual_physical_size()`.
- Forward declares `struct xe_device` and `struct xe_vram_region`.

## Control flow
- No runtime flow is implemented in the header. Callers allocate regions, probe the device, then query initialized geometry via accessors.

## Dependencies
- Includes `<linux/types.h>` for `u8` and `resource_size_t`.
- Concrete region layout is in `xe_vram_types.h`; implementation is in `xe_vram.c`.

## Integration points
- Used by device/tile memory setup, TTM VRAM manager initialization, BO placement code, and tests needing region sizing.

## Risks
- Accessors return 0 for NULL regions, which is convenient but can hide missing initialization if callers do not validate expected VRAM presence.
- Prototype changes must remain synchronized with `xe_vram.c`.

## Test/build signals
- Header guard `_XE_VRAM_H_` protects inclusion.
- The actual physical size accessor has KUnit export in the implementation.
