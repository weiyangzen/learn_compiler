# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_dc_resource_mgmt.c

## Purpose

This file maps DML pipe-combine decisions into Display Core `pipe_ctx` topology. It handles ODM and MPC pipe assignment, reuse of existing pipes where possible, pipe tree linking/unlinking, architecture-specific extraction of DML2.0 versus DML2.1 target factors, and final scaling/test-pattern callback updates.

## Important APIs/Data Structures

- `dml2_map_dc_pipes()` is the public entry point that updates `struct dc_state` pipe mappings from a DML display config and a DML-to-DC mapping table.
- `struct dc_plane_pipe_pool` tracks selected pipes for ODM slices and MPC combine rows.
- `struct dc_pipe_mapping_scratch` stores per-stream ODM info, MPC info, and the pipe pool.
- `struct dml2_dml_to_dc_pipe_mapping` maps DML stream/plane indices and pipe indices to DC stream/plane IDs.
- Helper groups include ID lookup (`get_plane_id`, `find_disp_cfg_idx_by_*`), pipe discovery, candidate selection, pipe assignment, ODM/MPC tree manipulation, factor extraction, and callback-based remapping.

## Control Flow

`dml2_map_dc_pipes()` first delegates to `map_dc_pipes_with_callbacks()` when configured. Otherwise it builds architecture-specific `ODMMode` and `DPPPerSurface` arrays: DML2.0 reads legacy display config hardware outputs, while DML2.1 reads `ctx->v21.mode_programming.programming`.

For each stream, it finds the display-config stream index, converts ODM mode to an ODM factor, calculates ODM slice boundaries, and maps stream-only ODM if no planes exist. For each plane on the stream, it finds a plane id and display-config plane index, chooses an MPC factor when ODM is bypassed, clears scratch, assigns pipes, links blend and ODM trees, asks resource callbacks to acquire secondary pipes, and frees no-longer-used pipes.

The callback mapping path computes source and target ODM/MPC factors for every stream/plane, unmaps reductions first, and then maps increases. This path uses resource callbacks rather than the legacy local tree-building path.

After mapping, the function validates the assignment placeholder, then rebuilds scaling params for pipes with planes and test-pattern params for top OTG pipes when callbacks are present.

## Dependencies

The file includes `dml2_mall_phantom.h`, `dml2_dc_types.h`, `dml2_internal_types.h`, `dml2_utils.h`, and `dml2_dc_resource_mgmt.h`. It depends heavily on DC resource types (`dc_state`, `pipe_ctx`, `dc_stream_state`, `dc_plane_state`, resource helpers, and callbacks) and DML2 context/configuration structs. It uses constants such as `MAX_PIPES`, `MAX_PLANES`, and local `MAX_ODM_FACTOR`/`MAX_MPCC_FACTOR`.

## Integration Points

Wrapper code calls `dml2_map_dc_pipes()` after DML mode support/programming determines required ODM and DPP counts. The function mutates `state->res_ctx.pipe_ctx` and calls resource callbacks such as `acquire_secondary_pipe_for_mpc_odm`, `update_pipes_for_plane_with_slice_count`, `update_pipes_for_stream_with_slice_count`, `build_scaling_params`, and `build_test_pattern_params`. For DML2.1 it reads final programming from `ctx->v21.mode_programming.programming`.

## Risks

The function mutates live pipe topology and assumes mapping arrays are valid. Several lookup failures assert but continue with sentinel indices in some helpers. `remove_pipes_from_blend_trees()` assigns `pipe->bottom_pipe = pipe->top_pipe` when a bottom pipe exists, which is a suspicious unlink operation and should be reviewed against intended tree semantics. The legacy validation function is mostly commented out, so many topology errors may only be caught later by DC resource code. Fixed pool dimensions support at most four ODM and four MPCC slices. DML2.1 phantom stream handling depends on SubVP callback correctness.

## Test/Build Signals

Tests should cover DML2.0 and DML2.1 paths, callback and non-callback mapping, ODM bypass/2:1/4:1, MPC split, stereo forcing two DPPs, phantom SubVP streams, stream-only ODM, and transitions that reduce then increase slice counts. Runtime signals include `ASSERT` hits, failed resource callbacks, incorrect scaling params, and DC state validation failures after pipe remapping.
