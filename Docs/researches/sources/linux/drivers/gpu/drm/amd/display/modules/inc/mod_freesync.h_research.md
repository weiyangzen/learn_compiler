# Research: sources/linux/drivers/gpu/drm/amd/display/modules/inc/mod_freesync.h

## Purpose
This public module header declares the FreeSync/VRR interface used by display code to create the module, calculate VRR timing parameters, build VRR info packets, and handle timing events.

## Important APIs/Data Structures
- `struct mod_freesync` is an opaque/dummy module handle in this header.
- `struct mod_freesync_caps`, `struct mod_freesync_config`, and `struct mod_vrr_params` describe support, requested state, refresh ranges, timing adjustment, BTR, fixed refresh, and flip interval workaround state.
- Public APIs include create/destroy, `mod_freesync_build_vrr_infopacket()`, `mod_freesync_build_vrr_params()`, preflip/vupdate handlers, nominal field-rate and vtotal calculations, and `mod_freesync_get_freesync_enabled()`.

## Control Flow
The header defines no implementation flow. Expected use is to build or update `mod_vrr_params` from a stream/config, react to preflip/vupdate events, then generate an info packet when `send_info_frame` is needed.

## Dependencies
It includes `mod_shared.h` and references display core types such as `struct dc`, `struct dc_stream_state`, `struct dc_plane_state`, `struct dc_info_packet`, and `struct dc_crtc_timing_adjust`.

## Integration Points
FreeSync integrates with info-packet construction through `enum vrr_packet_type` and `struct dc_info_packet`, and with display timing through stream and plane state. It is a public include for modules that need VRR state or packet generation.

## Risks
Refresh values are expressed in micro-Hz and durations in microseconds, so unit mistakes are easy. The header carries a TODO to remove references to `mod_freesync_caps`, suggesting legacy API surface. BTR/fixed/flip-interval substructures contain counters that must be updated consistently by the implementation.

## Test/Build Signals
Build signals are downstream users compiling against these declarations. Runtime validation should cover VRR disabled/inactive/active states, BTR inserted-frame accounting, fixed-refresh ramping, flip interval workaround state transitions, and info packet generation.
