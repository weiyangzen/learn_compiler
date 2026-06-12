# Research: sources/linux/drivers/gpu/drm/amd/display/modules/freesync/freesync.c

## Purpose
Implements AMD FreeSync/VRR support: creating module state, calculating vtotal ranges from refresh rates, handling below-the-range and fixed-refresh behavior, building FreeSync info packets, and updating VRR state around flips and vblank updates.

## Important APIs/data structures
Public APIs include `mod_freesync_create`, `mod_freesync_destroy`, `mod_freesync_calc_v_total_from_refresh`, `mod_freesync_build_vrr_infopacket`, `mod_freesync_build_vrr_params`, `mod_freesync_handle_preflip`, `mod_freesync_handle_v_update`, `mod_freesync_calc_nominal_field_rate`, and `mod_freesync_get_freesync_enabled`. `struct core_freesync` wraps the public module and `struct dc *`.

## Control flow
`build_vrr_params` clamps requested min/max refresh to timing and hardware limits, configures BTR/fixed/ramping state, and computes vtotal min/max. Preflip handling measures render time, then applies BTR or fixed refresh and flip-interval workaround detection. V-update handling programs inserted-frame durations, restores FreeSync ranges, performs static-screen ramping, and cleans workaround state. Info packet builders select FS v1/v2/v3 data/header formats, add HDR bits, compute checksum, and optionally repack DP SDP 1.3.

## Dependencies
Includes `dm_services.h`, `dc.h`, `mod_freesync.h`, and `core_types.h`. It depends on DC stream/plane timing, signal helpers, info packet types, timestamp helpers, and integer division helpers.

## Integration points
Called by display mode and flip paths to keep VRR timing and packets synchronized with stream state. Packet generation integrates with HDMI/DP stream encoders, and HDR transfer-function flags interact with FreeSync 2 signaling.

## Risks
Timing arithmetic uses microhertz, microseconds, nanoseconds, and pixel-clock units; unit mistakes cause visible VRR instability. BTR and fixed-refresh thresholds are heuristic. HDMI vtotal calculation has special ceiling behavior. Flip-interval workaround state must be cleaned when VRR state changes.

## Test/build signals
Build validates module API and DC timing types. Runtime signals include correct nominal field rate, vtotal min/max across min/max refresh, BTR entry/exit, fixed refresh ramping, valid HDMI/DP info packet checksums, and stable behavior under low frame rates and rapid flips.
