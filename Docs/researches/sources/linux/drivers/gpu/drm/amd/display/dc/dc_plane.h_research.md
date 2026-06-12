# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dc_plane.h

## Purpose
This header declares the public plane-state lifecycle and utility API for AMD DC display planes.

## Important APIs/Data Structures
- `union dc_plane_status_update_flags` indicates plane status updates such as page flip completion.
- `dc_create_plane_state`, `dc_plane_state_retain`, and `dc_plane_state_release` manage plane-state allocation and references.
- `dc_plane_get_status` returns the current `dc_plane_status` for a plane.
- `dc_plane_force_dcc_and_tiling_disable` and `dc_plane_copy_config` modify or copy plane configuration.

## Control Flow
There is no runtime flow in the header. Callers allocate plane states, configure addresses/formats/scaling from `dc_types.h` and `dc_hw_types.h`, attach them to a `dc_state`, and release references when the commit or validation path is done.

## Dependencies
The API depends on `dc.h` and the plane-state structures defined in broader DC headers. Implementations interact with state/resource management and hardware validation.

## Integration Points
This is the primary plane-facing API used by DRM integration code and DC commit paths when creating, updating, copying, or querying surface state.

## Risks
Reference imbalance can leak or prematurely destroy plane states. Forcing DCC/tiling disable changes memory-layout assumptions and must remain aligned with framebuffer allocation and hardware programming.

## Test/Build Signals
Build signals are prototype matches with plane-state users. Runtime signals include successful plane creation, update, flip completion status, and correct behavior with DCC/tiled and forced-linear paths.
