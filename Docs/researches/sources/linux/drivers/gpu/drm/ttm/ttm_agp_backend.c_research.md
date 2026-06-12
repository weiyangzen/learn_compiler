# Research: sources/linux/drivers/gpu/drm/ttm/ttm_agp_backend.c

## Purpose
This file implements an AGP-backed `ttm_tt` variant. It allocates AGP memory, binds TT pages into an AGP aperture, unbinds/frees AGP memory, and creates/destroys AGP TT objects.

## Important APIs/Data Structures
The main data structure is `struct ttm_agp_backend`, embedding `struct ttm_tt` with `struct agp_memory *mem` and `struct agp_bridge_data *bridge`. Exported APIs are `ttm_agp_bind()`, `ttm_agp_unbind()`, `ttm_agp_is_bound()`, `ttm_agp_destroy()`, and `ttm_agp_tt_create()`.

## Control Flow
Creation allocates `ttm_agp_backend`, records the AGP bridge, and initializes the embedded TT with write-combined caching. Bind allocates AGP memory for all TT pages, substitutes `ttm_glob.dummy_read_page` for missing pages, selects cached or uncached AGP memory type, and binds at the resource start offset. Unbind checks whether memory exists and is bound, unbinds it if needed, otherwise frees and clears it. Destroy unbinds outstanding AGP memory, finalizes the embedded TT, and frees the wrapper.

## Dependencies
The implementation depends on Linux AGP backend APIs, `ttm_tt_init()`/`ttm_tt_fini()`, `ttm_resource`, global TTM dummy page state from `ttm_device.c`, and kernel allocation/export APIs.

## Integration Points
Drivers with AGP apertures can use this as their TT creation path in `ttm_device_funcs`. BO move/bind paths can call the exported bind/unbind helpers when a TT-backed BO is placed into AGP-managed memory.

## Risks
`ttm_agp_unbind()` returns immediately after `agp_unbind_memory()` and does not free memory in that branch, relying on later calls/state transitions. Bind failure logs an error but leaves `agp_be->mem` assigned, so callers must unwind carefully. Missing TT pages map to a global dummy page, which is safe for reads but important for correctness assumptions.

## Test/Build Signals
There is no direct KUnit file in this subset for AGP. Build coverage depends on AGP configuration and symbol consumers; runtime confidence comes from drivers using the AGP TT backend.
