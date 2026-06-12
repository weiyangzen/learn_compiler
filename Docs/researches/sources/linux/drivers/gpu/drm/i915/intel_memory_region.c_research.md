# Research: sources/linux/drivers/gpu/drm/i915/intel_memory_region.c

## Purpose
This file implements i915 memory-region discovery, creation, lookup, debugging, availability reporting, optional I/O memory tests, and driver release. It abstracts system, local, stolen-system, stolen-local, and mock-like memory regions behind `struct intel_memory_region` and region ops.

## Important APIs/Data Structures
- `intel_region_map[]` maps internal region IDs to UAPI memory classes and instances.
- Lookup helpers: `intel_memory_region_lookup()` and `intel_memory_region_by_type()`.
- Type helpers: `intel_memory_type_is_local()` and `intel_memory_type_str()`.
- Region lifecycle: `intel_memory_region_create()`, `intel_memory_region_destroy()`, `intel_memory_regions_hw_probe()`, `intel_memory_regions_driver_release()`.
- Allocation/debug helpers: `intel_memory_region_reserve()`, `intel_memory_region_debug()`, `intel_memory_region_avail()`, `intel_memory_region_set_name()`.
- Memory test helpers: `iomemtest()`, `iopagetest()`, and `__iopagetest()`.

## Control Flow
Hardware probe iterates the driver's region mask, maps each enabled region ID to a type/instance, calls the appropriate backend setup for system, stolen-local, or stolen-system memory, records successful regions in `i915->mm.regions`, and logs region sizes. Region creation allocates and initializes the struct, runs backend `init`, optionally tests I/O memory, and unwinds through backend `release` on failure. Driver release fetches and clears each region pointer before destroying it.

## Dependencies
- `intel_memory_region.h` for structure and ops contracts.
- GEM shmem, TTM system, and stolen-memory setup functions called by type.
- `i915_ttm_buddy_manager` for reservation, debug, and availability of local-memory managers.
- Linux I/O mapping and random helpers for optional memory tests.
- DRM logging and UAPI i915 memory class values.

## Integration Points
- GEM object creation uses regions and region ops for backend-specific allocation.
- TTM-backed local memory exposes availability through the buddy manager.
- `i915->mm.stolen_region` is set when stolen memory setup succeeds.
- Debug printers consume region names, resource ranges, and manager state.

## Risks
- Probe failure must release all previously initialized regions or leave dangling global pointers.
- Optional memory testing writes to mapped I/O memory and must only run on valid regions.
- `intel_memory_region_reserve()` assumes the region is not a range manager and that `region_private` is a TTM manager.
- Object lists must be empty at destruction; leaks cause warnings and can block freeing.

## Test/Build Signals
- `CONFIG_DRM_I915_DEBUG_GEM` and `i915->params.memtest` enable I/O memory testing.
- Selftests include `selftests/intel_memory_region.c` and `selftests/mock_region.c`.
- Debug logs report configured memory regions and I/O apertures.
