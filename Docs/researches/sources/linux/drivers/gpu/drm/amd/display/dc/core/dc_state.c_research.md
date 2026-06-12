# Research: sources/linux/drivers/gpu/drm/amd/display/dc/core/dc_state.c

## Purpose

`dc_state.c` manages `struct dc_state`, the display-core transaction/state object containing active streams, stream statuses, planes, resource context, bandwidth context, link-encoder tracking, and SubVP phantom resources. It provides creation, copying, reference counting, stream/plane membership changes, phantom stream/plane helpers, and small state-query helpers used by resource validation and stream programming.

## Important APIs and Data Structures

- State lifetime: `dc_state_create`, `dc_state_create_copy`, `dc_state_copy`, `dc_state_copy_current`, `dc_state_create_current_copy`, `dc_state_construct`, `dc_state_destruct`, `dc_state_retain`, and `dc_state_release`.
- Stream membership: `dc_state_add_stream`, `dc_state_remove_stream`, `dc_state_get_stream_status`, and `dc_state_get_stream_from_id`.
- Plane membership: `dc_state_add_plane`, `dc_state_remove_plane`, `dc_state_rem_all_planes_for_stream`, and `dc_state_add_all_planes_for_stream`.
- Phantom/SubVP helpers: create, release, add, remove, and query functions for phantom streams and planes, including `dc_state_add_phantom_stream`, `dc_state_remove_phantom_streams_and_planes`, and `dc_state_release_phantom_streams_and_planes`.
- Cursor/SubVP state: setters/getters for `subvp_limit_cursor_size` and `cursor_size_limit_subvp`, plus `dc_state_can_clear_stream_cursor_subvp_limit`.
- Core structures are `struct dc_state`, `struct resource_context`, `struct pipe_ctx`, `struct dc_stream_state`, `struct dc_stream_status`, and `struct dc_plane_state`.

## Control Flow

State creation allocates `struct dc_state`, copies the base DML instance from `dc`, constructs per-state resource tracking, optionally creates DML2 contexts under `CONFIG_DRM_AMD_DC_FP`, sets power-source defaults, and initializes the refcount. Copying starts with a full structure copy, then rewrites internal `pipe_ctx` relationship pointers so copied pipes point into the destination array. It also retains streams, planes, and phantom resources represented in the copied state. DML2 contexts are either preserved and copied into an existing destination or newly created for a new copy.

Adding a stream appends the stream to `state->streams`, retains it, increments `stream_count`, and asks `resource_add_otg_master_for_stream_output` to allocate stream-output resources. Removing a stream first reduces stream ODM slice count to one, removes the OTG master resource, finds the stream in the array, releases any stream-owned 3DLUT, releases the stream reference, and compacts `streams` plus `stream_status`.

Adding a plane finds stream status and the stream OTG master, then asks `resource_append_dpp_pipes_for_plane_composition` to attach DPP pipe resources. On failure it first tries removing MPC combine on existing streams, then progressively reduces ODM slice count to free pipes. Successful attachment appends and retains the plane in the stream status. Removing a plane releases its DPP pipe composition, releases the status-held plane reference, and compacts the plane list.

Phantom stream/plane flow creates normal stream/plane objects, tracks them in separate fixed-size arrays, marks them phantom, and adds them to the state through the regular stream/plane paths. Phantom stream addition also sets `mall_stream_config` pairing between main and phantom streams and enables main-stream SubVP cursor limits. Removal clears SubVP metadata and uses the regular stream/plane removal paths before releasing tracked phantom ownership.

## Dependencies

This file depends on `dc_types.h`, `core_types.h`, `core_status.h`, private state/stream/plane headers, `dm_services.h`, `resource.h`, and `link_enc_cfg.h`. Optional DML2 support depends on `dml2_wrapper.h` and `dml2_internal_types.h`. It calls many resource-layer functions from `dc_resource.c`, stream helpers from `dc_stream.c`, plane helpers from plane code, and link-encoder configuration initialization.

## Integration Points

`dc_state` is the working object passed into validation, bandwidth calculation, commit preparation, and current-state copying. `dc_stream.c` uses `dc_state_get_stream_status` to locate stream status in `dc->current_state`. `dc_resource.c` depends on this file for stream/plane add/remove behavior and registers several callbacks from this file into DML2. SubVP support is split across this file, resource topology management, and DML2/SVP callbacks.

## Risks

- `dc_state_copy_internal` uses `memcpy` and then repairs only known self-referential pipe pointers; future internal pointers in `dc_state` or nested resource structures could become stale if not handled.
- Stream addition retains the stream before resource allocation; failure handling depends on later state destruction or caller cleanup to avoid mismatched references.
- Plane addition has complex fallback behavior that mutates pipe topology while searching for resources; failure paths must leave `state` coherent.
- Phantom tracking arrays are bounded by `MAX_PHANTOM_PIPES`; tracking failure is not always propagated after object creation.
- Stream and plane arrays are compacted manually, so off-by-one and stale status data are important regression risks.
- Cursor/SubVP limit clearing depends on stream status lookup and cursor attribute validation from `dc_stream.c`.

## Test and Build Signals

Build coverage should include configurations with and without `CONFIG_DRM_AMD_DC_FP` and DML2 enabled. Runtime signals include atomic state duplication, stream hotplug/modeset, plane add/remove, MPO changes, ODM/MPC slice fallback, SubVP phantom creation/removal, and cursor fallback behavior. Relevant failures include refcount leaks or underflows, stale pipe pointer crashes after state copies, missing stream status after compaction, failed validation after plane fallback, and phantom stream/plane leaks.
