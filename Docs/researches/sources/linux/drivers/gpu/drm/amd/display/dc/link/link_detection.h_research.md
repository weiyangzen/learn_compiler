# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/link_detection.h

## Purpose
Declares link detection, connection classification, remote sink, status, HDCP capability, MST reset, and DPRX state APIs.

## Important APIs/Data Structures
- Declares `link_detect`, `link_detect_connection_type`, `link_add_remote_sink`, `link_remove_remote_sink`, `link_reset_cur_dp_mst_topology`, `link_get_status`, `link_is_hdcp14`, `link_is_hdcp22`, and `link_clear_dprx_states`.
- Includes `link_service_types.h`.
- Uses `struct dc_link`, `struct dc_sink`, `struct dc_sink_init_data`, `struct dc_link_status`, `enum dc_detect_reason`, `enum dc_connection_type`, and `enum signal_type`.

## Control Flow
- No runtime control flow; implementation is in `link_detection.c`.

## Dependencies
- Consumers must obey reference ownership for remote sinks and pass valid EDID buffers to `link_add_remote_sink`.
- Functions are registered into `link_service` by the factory.

## Integration Points
- Provides the detection category of link service.
- MST manager and DRM display detection paths use these declarations to update link/sink state.

## Risks
- API includes both local detection and remote sink mutation; misuse can desynchronize `sink_count` and sink references.
- `link_get_status` returns an internal pointer, so callers must not retain it beyond link lifetime.

## Test/Build Signals
- Compile success validates service table assignments and implementation prototypes.
- Functional signals are monitor hotplug, MST remote sink add/remove, and HDCP capability queries.
