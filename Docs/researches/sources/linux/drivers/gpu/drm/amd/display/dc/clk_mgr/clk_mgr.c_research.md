# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/clk_mgr.c

## Purpose
`clk_mgr.c` is the generic clock-manager factory and utility layer for AMD Display Core. It counts active displays/planes, coordinates optimized power states around eDP PSR/Replay, creates the ASIC-specific clock manager, and destroys it.

## Important APIs/Data Structures
Exports include `clk_mgr_helper_get_active_display_cnt`, `clk_mgr_helper_get_active_plane_cnt`, `clk_mgr_exit_optimized_pwr_state`, `clk_mgr_optimize_pwr_state`, `dc_clk_mgr_create`, and `dc_destroy_clk_mgr`. Key structures are `dc_context`, `hw_asic_id`, `clk_mgr`, `clk_mgr_internal`, ASIC-specific clock-manager structs, `pp_smu_funcs`, and `dccg`.

## Control Flow
The helper counters iterate `dc_state` streams and stream statuses, excluding SubVP phantom displays from active-display count. Power-state helpers find eDP links, cache or restore PSR allow-active state, call Replay helpers, then invoke hardware sequencer power hooks. `dc_clk_mgr_create` switches on chip family and hardware revision, allocates the right clock-manager structure, and calls the matching constructor. `dc_destroy_clk_mgr` calls generation-specific destroy hooks for DCN managers under `CONFIG_DRM_AMD_DC_FP`, then frees the allocation.

## Dependencies
The file depends on ASIC revision macros from `dal_asic_id.h`, Display Core types, `dccg`, `clk_mgr_internal.h`, `dc_state_priv.h`, `link_service.h`, and every generation-specific clock-manager header referenced by the factory.

## Integration Points
This is the entry point used by Display Core initialization to obtain a `struct clk_mgr`. Its constructor dispatch must align with the object list in `clk_mgr/Makefile` and the available ASIC-specific constructors. It also integrates with link services for PSR/Replay and hardware sequencer optimized power-state callbacks.

## Risks
The factory contains many revision-specific branches; a missing or wrong ASIC macro can allocate the wrong manager or return an uninitialized base. Some VI/RV branches return a base after allocation even if no constructor branch matches. Destroy logic must mirror creation for specialized DCN allocations to avoid leaks or wrong casts.

## Test/Build Signals
Build signals include successful compilation/linking for all configured ASIC families. Runtime confidence requires probing representative SI/CI/KV/CZ/VI/AI and DCN families, plus testing PSR/Replay optimized power-state transitions on eDP systems.
