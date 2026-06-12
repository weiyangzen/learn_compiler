# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/link_resource.c

## Purpose
Implements small accessors for current link resources and a compact resource map used to preserve/restore HPO DP encoder availability decisions.

## Important APIs/Data Structures
- Exports `link_get_cur_link_res`, `link_get_cur_res_map`, and `link_restore_res_map`.
- Uses `struct dc`, `struct dc_link`, `struct link_resource`, `struct pipe_ctx`, current `dc_state`, and HPO DP recycle-map bit fields.

## Control Flow
- `link_get_cur_link_res` clears the output resource and scans top-level pipes in `dc->current_state` for a stream using the target link, then copies that pipe's `link_res`.
- `link_get_cur_res_map` records links whose sink reports 128b/132b capability but whose current settings are not using 128b/132b, treating their HPO DP encoder as recyclable.
- `link_restore_res_map` uses the saved recycle map and available HPO encoder count to cap excess links by downgrading verified 128b/132b link capability to HBR3 when not enough HPO encoders exist.

## Dependencies
- Includes `link_resource.h` and DP capability helpers.
- Depends on `dc->caps.dp_hpo`, `dc->res_pool->hpo_dp_link_enc_count`, link arrays, and DP encoding format helpers.

## Integration Points
- Registered into `link_service` by `link_factory.c`.
- Used by higher-level state/resource transitions to snapshot and restore link resource constraints across validation or commit phases.

## Risks
- Resource restoration mutates `verified_link_cap.link_rate`; callers must understand this is a capability clamp, not just a resource bookkeeping operation.
- Pipe scan returns the first top pipe for a link, which assumes the top pipe contains the authoritative `link_res`.
- Bit packing supports only link indices fitting the defined map mask/shift.

## Test/Build Signals
- Build validates resource map macros and DP capability helper linkage.
- Runtime signals include correct 128b/132b capability retention/downgrade when HPO DP encoders are oversubscribed.
