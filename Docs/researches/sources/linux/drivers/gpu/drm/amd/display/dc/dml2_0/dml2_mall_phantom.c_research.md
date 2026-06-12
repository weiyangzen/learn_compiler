# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_mall_phantom.c

## Purpose
This file implements DML2.0 SubVP/MALL phantom-pipe helpers for AMD display validation. It decides when a real pipe can be paired with a phantom stream/plane, computes MALL cache-way demand, performs static schedulability checks for SubVP plus SubVP/VBLANK/DRR cases, and mutates `dc_state` to add or remove phantom display objects.

## Important APIs and data structures
- `dml2_helper_calculate_num_ways_for_subvp()` estimates cache ways from phantom pipe viewport, MALL block geometry, DCC state, cache line size, and total CAB allocation.
- `dml2_svp_add_phantom_pipe_to_dc_state()` is the main creation entry point; it gates SubVP, merges existing split/ODM pipes, selects a main pipe, reads DML SubVP height/startup data, and creates phantom stream/plane objects.
- `dml2_svp_remove_all_phantom_pipes()` removes phantom streams and planes and clears plane `is_phantom` flags.
- `dml2_svp_validate_static_schedulability()` dispatches to SubVP plus SubVP, VBLANK, or DRR timing checks based on DML's DRAM clock-change support result.
- Key structures are `struct dml2_context`, `struct dc_state`, `struct pipe_ctx`, `struct dc_stream_state`, `struct dc_plane_state`, and `struct dml_mode_support_info_st`.

## Control flow
The add path rejects forced-disable, null state, stream-without-plane, and MPO configurations. It merges unsupported pipe splits/ODM, rebuilds scaling parameters, checks free-pipe availability, chooses a SubVP candidate by refresh/frame time and active DRAM latency margin, then creates a phantom stream and cloned phantom planes. Phantom timing is derived from the main stream with reduced vertical active size, firmware/pstate delay lines, swath margin, and a CVT-RB vblank cap.

Schedulability runs independently after DML classifies the power-management mode. The SubVP plus SubVP path computes the largest phantom microschedule and checks both main active windows after worst-case vblank overlap. The VBLANK path finds one non-SubVP pipe, delegates DRR streams to `dml2_svp_drr_schedulable()`, otherwise checks whether the SubVP active window fits prefetch, one vblank frame, and the larger of MALL region or vblank blanking.

## Dependencies
The file depends on `dml2_dc_types.h`, `dml2_internal_types.h`, `dml2_utils.h`, and `dml2_mall_phantom.h`. It relies heavily on `ctx->config.svp_pstate.callbacks` for creating, adding, removing, releasing, classifying, pairing, and scaling phantom resources. It also uses DML getter state such as `dml_get_vstartup_calculated()` and `vba` latency margins in `context->bw_ctx.dml.vba`.

## Integration points
The DML2 wrapper calls these helpers around validation and programming when SubVP is possible. The resulting phantom resources feed back into `map_dc_state_into_dml_display_cfg()`, which marks planes as `sub_viewport` or `phantom_pipe` MALL users, and into `dml2_calculate_rq_and_dlg_params()`, which gives phantom pipes special DET/unbounded-request treatment.

## Risks
- Several calculations divide by timing fields and MALL config fields; invalid zero values would be catastrophic.
- `assign_subvp_pipe()` currently uses a hardcoded `free_pipes = 2` instead of `get_num_free_pipes()`, which may diverge from actual pipe availability.
- Pipe merging mutates resource topology and clears DSC/plane/stream resources; callback correctness is essential to avoid leaked or stale resource state.
- Timing checks use integer microsecond approximations and narrow integer types in some paths, so very large timings could overflow or lose precision.

## Test/build signals
Build coverage comes from the AMD display driver when DML2.0 and DC floating-point paths are compiled. Useful runtime validation signals are successful mode validation with SubVP enabled, correct phantom stream pairing in `dc_state`, stable MALL way counts, and no assertions from the static schedulability guards.
