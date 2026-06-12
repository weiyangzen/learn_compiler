# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/link_validation.h

## Purpose
Declares link timing, DP tunnel bandwidth, DP link bandwidth, and hblank sizing validation APIs.

## Important APIs/Data Structures
- Declares `link_validate_mode_timing`, `link_validate_dp_tunnel_bandwidth`, `dp_link_bandwidth_kbps`, and `dp_required_hblank_size_bytes`.
- Includes `link_service_types.h`.
- Uses `struct dc_stream_state`, `struct dc_link`, `struct dc_crtc_timing`, `struct dc`, `struct dc_state`, `struct dc_link_settings`, and `struct dp_audio_bandwidth_params`.

## Control Flow
- No runtime control flow; this header defines the service contract implemented in `link_validation.c`.

## Dependencies
- Used by link factory/service registration and DPMS/HWSS computations.
- Depends on shared DC status and timing/link setting types.

## Integration Points
- Exposed through `link_service` for mode validation and bandwidth calculations.
- DPMS code uses the DP bandwidth formulas indirectly in payload/hblank programming.

## Risks
- These APIs mix validation and formula helpers; callers must interpret `enum dc_status` versus raw bandwidth/byte return values correctly.
- Pointer arguments are not optional in implementation paths.

## Test/Build Signals
- Compile success validates prototype alignment.
- Functional validation comes from mode-set rejection/acceptance and DP audio/hblank behavior.
