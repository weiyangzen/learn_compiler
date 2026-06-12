# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_dpia.h

## Purpose
`link_dp_dpia.h` declares the USB4 DPIA/DP tunneling helpers implemented by `link_dp_dpia.c`. It provides a narrow interface for reading tunneling capabilities, querying DPIA HPD, and deciding per-stream DP tunnel settings.

## Important APIs/Data Structures
The exported functions are `dpcd_get_tunneling_device_data`, `dpia_query_hpd_status`, and `link_decide_dp_tunnel_settings`. The header depends on `struct dc_link`, `struct dc_stream_state`, and `struct dc_tunnel_settings` from `link_service.h`. The API comments specify that the capability function updates link capability state and that HPD query returns true for HPD high.

## Control Flow
There is no executable control flow in the header. It establishes a sequence expected by callers: read DPCD tunneling data into `dc_link`, query current HPD state when needed, and then derive tunnel settings for a stream.

## Dependencies
The only direct include is `link_service.h`, which supplies the link, stream, and tunnel-setting declarations. The implementation also depends on DPCD and DMUB details, but this header intentionally hides those from callers.

## Integration Points
DP capability detection, USB4 bandwidth allocation, stream validation, and hotplug handling all use the state and settings exposed by this interface. The tunnel-setting function is the handoff from link capability state into stream-level configuration.

## Risks
The header does not encode ordering constraints, so callers must ensure capability data has been populated before deciding tunnel settings. It also exposes HPD as a simple boolean even though the implementation updates persistent `link->hpd_status` and logs DMUB command failures.

## Test/Build Signals
Build validation catches signature drift between this header and `link_dp_dpia.c`. Functional signals include successful USB4 DP tunnel detection, HPD updates for DPIA links, and tunnel settings being present only for DP SST/MST streams.
