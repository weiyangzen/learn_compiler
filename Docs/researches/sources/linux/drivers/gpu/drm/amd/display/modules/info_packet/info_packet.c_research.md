# Research: sources/linux/drivers/gpu/drm/amd/display/modules/info_packet/info_packet.c

## Purpose
This file builds display info packets for DP VSC SDP colorimetry/PSR/Panel Replay/3D, HDMI Vendor Specific InfoFrames, and Adaptive Sync SDP packets.

## Important APIs/Data Structures
- `set_vsc_packet_colorimetry_data()` fills DP VSC payload bytes for pixel encoding, colorimetry, color depth, range, and content type.
- `mod_build_vsc_infopacket()` chooses VSC revision 1, 2, 4, 5, 6, or 7 based on 3D, PSR, Replay, Panel Replay, and colorimetry needs.
- `mod_build_hf_vsif_infopacket()` builds HDMI VSIF for 3D or HDMI VIC modes and computes checksum.
- Adaptive Sync builders produce v1 or v2 SDPs using `enum adaptive_sync_type` and `struct AS_Df_params`.

## Control Flow
VSC building first determines packet revision, returns early if no VSC packet is needed, fills headers/payload for the chosen revision, then optionally writes 3D and colorimetry data. HDMI VSIF building validates whether 3D or HDMI VIC is needed, writes IEEE OUI and mode fields, computes checksum, and marks the packet valid. Adaptive Sync dispatch chooses v1 or v2 based on sink type and Panel Replay state.

## Dependencies
The file includes `mod_info_packet.h`, `core_types.h`, `dc_types.h`, `mod_shared.h`, `mod_freesync.h`, and `dc.h`. It relies heavily on stream timing, link PSR/replay settings, color-space enums, pixel encoding, color depth, and `struct dc_info_packet`.

## Integration Points
Display stream programming code calls these builders before programming secondary data packets or HDMI infoframes. FreeSync/Adaptive Sync code supplies packet type and duration parameters through public headers.

## Risks
Packet header and payload constants are spec-sensitive. Revision priority matters: Panel Replay can override PSR/colorimetry choices. The code assumes valid `stream->link` for VSC and Adaptive Sync v2 cases. HDMI checksum correctness depends on exact payload length.

## Test/Build Signals
Build signal is inclusion through the info_packet Makefile. Runtime validation should inspect generated headers/payloads for DP VSC revisions, HDMI 3D and HDMI VIC VSIF, Adaptive Sync v1/v2, colorimetry for RGB/YCbCr/BT.2020, and packet `valid` flags.
