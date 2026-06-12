# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dc_state_priv.h

## Purpose

`dc_state_priv.h` declares private state-management helpers, mostly for SubVP and phantom stream/plane handling. It extends public DC state operations with internal pairing, metadata, and cursor-limit controls.

## Important APIs/Data Structures

- Lookup helpers include `dc_state_get_stream_from_id()`, `dc_state_get_pipe_subvp_type()`, `dc_state_get_stream_subvp_type()`, and `dc_state_get_paired_subvp_stream()`.
- Phantom lifecycle helpers create and release phantom streams and planes.
- Phantom composition helpers add/remove phantom streams and planes and add/remove all phantom planes for a stream.
- Cleanup helpers remove or release all phantom streams and planes.
- Feature-state helpers include `dc_state_is_fams2_in_use()`, cursor/SubVP limit setters/getters, `dc_state_can_clear_stream_cursor_subvp_limit()`, and `dc_state_is_subvp_in_use()`.

## Control Flow

Internal SubVP logic identifies whether a pipe or stream is main, phantom, or none; creates phantom resources from main resources; adds them to a state with pairing metadata; applies cursor limitations when needed; and later removes or releases phantom resources during validation cleanup or commit transitions.

## Dependencies

The header includes `dc_state.h` and `dc_stream.h`. It relies on `pipe_ctx`, `dc`, `dc_state`, stream, plane, `mall_stream_type`, and `dc_status` definitions from display core.

## Integration Points

These helpers are used by validation and resource code that supports SubVP, FAMS2, phantom streams, and cursor restrictions. They bridge normal public state composition with internal power/performance features that require hidden stream and plane objects.

## Risks

- Phantom resources must be paired and released exactly once; leaks or double releases can occur if validation fails mid-flow.
- Cursor-limit state can persist incorrectly if clear conditions are wrong.
- SubVP type detection depends on current state metadata and pipe topology, so stale state can misclassify resources.

## Test/Build Signals

Build coverage requires SubVP and state implementation files to include this header. Runtime signals include SubVP validation, phantom plane cleanup after failed commits, FAMS2 usage detection, and cursor-limit transitions across mode changes.
