# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/link_validation.c

## Purpose
Owns timing validation against link, dongle, receiver, DP tunnel, and audio/hblank constraints. It also exposes DP bandwidth formulas used by other link layers.

## Important APIs/Data Structures
- Exports `link_validate_mode_timing`, `link_validate_dp_tunnel_bandwidth`, `dp_link_bandwidth_kbps`, and `dp_required_hblank_size_bytes`.
- Uses `struct dc_crtc_timing`, `struct dpcd_caps`, `struct dc_dongle_caps`, `struct dc_state`, `struct dc_validation_dpia_set`, and `struct dp_audio_bandwidth_params`.
- Defines private `struct dp_audio_layout_config` for audio SDP/hblank calculations.

## Control Flow
- TMDS clock calculation adjusts pixel clock for YCbCr 4:2:0/4:2:2 and color depth.
- Active dongle timing validation checks converter type, pixel encoding, color depth, 3D format, FRL/TMDS bandwidth, and DFP capability extension limits.
- DP timing validation enforces VSC SDP for YCbCr420, allows VGA fail-safe, compares required timing bandwidth with verified link bandwidth, and checks max uncompressed pixel rate when DSC is absent.
- DP tunnel validation groups streams by DPIA link and sums required timing bandwidth before calling tunnel bandwidth validation.
- Hblank sizing estimates worst-case audio SDP and DSC overhead for DP 8b/10b MST and 128b/132b paths.

## Dependencies
- Includes `link_validation.h`, DP capability, DPIA bandwidth, and resource headers.
- Depends on `dc_bandwidth_in_kbps_from_timing`, DP encoding helpers, FEC decisions, fixed-point math helpers, and DPIA tunnel validation.

## Integration Points
- Registered into `link_service` by `link_factory.c`.
- DPMS HPO hblank programming calls the bandwidth helper.
- Mode validation uses these results to reject modes exceeding dongle or DP link limits before programming.

## Risks
- Several calculations use integer arithmetic and fixed assumptions such as 4 logical lanes, 16 DSC slices, and SDP split disabled for worst-case hblank.
- Unsupported or undefined color depths assert in some branches but may also fall through to rejection.
- DP tunnel validation iterates with `i < MAX_PIPES && i < new_ctx->stream_count` while indexing `new_ctx->streams[i]`; unusual stream/pipe layouts need scrutiny.

## Test/Build Signals
- Build coverage must include DP, DPIA, DSC, and fixed-point helpers.
- Runtime validation should test active/passive dongles, DP bandwidth-limited modes, DSC modes, USB4 DP tunnel oversubscription, and audio hblank requirements.
