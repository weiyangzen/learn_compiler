# Research: sources/linux/drivers/gpu/drm/amd/display/modules/inc/mod_info_packet.h

## Purpose
This header declares helpers for constructing display info packets, especially DP VSC packets, HDMI Forum VSIF packets, and Adaptive Sync SDP packets.

## Important APIs/Data Structures
- Public builders: `set_vsc_packet_colorimetry_data()`, `mod_build_vsc_infopacket()`, `mod_build_hf_vsif_infopacket()`, `mod_build_adaptive_sync_infopacket()`, and version-specific Adaptive Sync builders.
- `enum adaptive_sync_type` distinguishes DP, PCON whitelist/non-whitelist, eDP, and none.
- `enum adaptive_sync_sdp_version`, `struct frame_duration_op`, and `struct AS_Df_params` describe Adaptive Sync SDP version and duration-change support.

## Control Flow
The header does not implement flow. Callers choose the builder based on stream/link capabilities and provide a `struct dc_info_packet` destination for the implementation to fill and mark valid.

## Dependencies
It includes `dm_services.h` and `mod_shared.h`, and forward-declares `struct dc_stream_state`, `struct dc_info_packet`, and `struct mod_vrr_params`. It also uses `enum dc_color_space` and `enum color_transfer_func`.

## Integration Points
The declarations are implemented by `modules/info_packet/info_packet.c`. FreeSync/VRR and display stream programming code use these helpers to produce packets for hardware programming.

## Risks
The public API accepts raw pointers and assumes valid stream/link substructures. Adaptive Sync type selection must match sink capabilities, especially PCON and Panel Replay cases.

## Test/Build Signals
Build signals are successful compilation of packet-builder callers. Runtime signals include valid packet headers/payloads for VSC colorimetry, HDMI 3D/4K VSIF, and Adaptive Sync SDP v1/v2.
