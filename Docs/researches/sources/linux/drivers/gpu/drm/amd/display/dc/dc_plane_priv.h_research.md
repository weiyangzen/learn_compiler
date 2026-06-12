# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dc_plane_priv.h

## Purpose
This private header declares internal plane-state construction, destruction, and pipe-mask lookup helpers used inside DC implementation code.

## Important APIs/Data Structures
- `dc_plane_construct` initializes a `dc_plane_state` with a `dc_context`.
- `dc_plane_destruct` tears down plane-state internals.
- `dc_plane_get_pipe_mask` maps a plane state to the set of active pipes in a `dc_state`.

## Control Flow
There is no executable flow in the header. Implementations use these helpers during allocation/free paths and when commit logic needs to know which hardware pipes currently use a plane.

## Dependencies
The declarations depend on `core_types.h` for internal `dc_state`, `dc_context`, and `dc_plane_state` definitions.

## Integration Points
This header is an internal bridge between public plane lifetime APIs and the resource/pipe allocation logic in DC.

## Risks
These helpers are private because they rely on DC internal invariants. Incorrect construction/destruction ordering can break reference ownership, while a wrong pipe mask can cause stale programming or missed updates.

## Test/Build Signals
Build signals are internal prototype consistency. Runtime signals include correct pipe association for multi-plane commits, plane removal, and updates spanning split or multi-pipe configurations.
