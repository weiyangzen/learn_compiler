# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dc_state.h

## Purpose

`dc_state.h` declares the public lifecycle and composition API for `struct dc_state`, the display-core context that groups streams, planes, and derived resource state for validation and commits.

## Important APIs/Data Structures

- Lifecycle functions include `dc_state_create()`, copy/current-copy helpers, `dc_state_construct()`, `dc_state_destruct()`, `dc_state_retain()`, and `dc_state_release()`.
- Stream composition functions include `dc_state_add_stream()` and `dc_state_remove_stream()`.
- Plane composition functions include `dc_state_add_plane()`, `dc_state_remove_plane()`, `dc_state_rem_all_planes_for_stream()`, and `dc_state_add_all_planes_for_stream()`.
- `dc_state_get_stream_status()` returns mutable stream status for a stream within a state.

## Control Flow

The declared flow is: create or copy a state, add/remove streams, add/remove planes for each stream, validate and commit through higher-level DC APIs, then release the state. Retain/release allow states to be shared safely across validation and commit boundaries.

## Dependencies

The header includes `inc/core_status.h` for `enum dc_status`. It relies on externally declared `struct dc`, `struct dc_state`, `struct dc_stream_state`, `struct dc_plane_state`, and `struct dc_state_create_params`.

## Integration Points

This is the main API used by atomic commit preparation, validation, and resource assignment. Stream and plane public APIs feed objects into these state helpers, while commit code consumes the resulting `dc_state`.

## Risks

- State composition has strict ownership semantics; incorrect retain/release or copy behavior can corrupt active state.
- Adding and removing planes must keep stream status and pipe resources synchronized.
- Public functions expose mutable state, so callers must follow DC validation/commit ordering and locking expectations.

## Test/Build Signals

Build signals include all state implementation files matching these prototypes. Behavioral signals include atomic commit tests for stream add/remove, plane add/remove, full plane replacement, state copy/release stress, and correct status after failed validation.
