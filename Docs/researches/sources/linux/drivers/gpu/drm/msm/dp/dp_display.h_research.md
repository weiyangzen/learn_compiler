# Research: sources/linux/drivers/gpu/drm/msm/dp/dp_display.h

## Purpose

`dp_display.h` defines the public DP display object consumed by MSM KMS, DRM bridge code, audio code, and debug/snapshot paths. It intentionally hides the implementation-private AUX/link/panel/control internals while exposing the display identity, connector state, audio state, PSR support, and display-level helper functions.

## Important APIs/Data Structures

- `DP_MAX_PIXEL_CLK_KHZ` caps DP/eDP pixel clock validation at 675 MHz before controller-specific bandwidth checks.
- `struct msm_dp` contains the DRM device, platform device, connector, optional downstream bridge, `link_ready`, `audio_enabled`, `power_on`, connector type, eDP flag, internal HPD flag, audio handle, and PSR support flag.
- `msm_dp_display_get_modes()` returns modes already acquired through the panel/sink path.
- `msm_dp_display_check_video_test()` and `msm_dp_display_get_test_bpp()` expose compliance-test video state.
- `msm_dp_display_signal_audio_start()` and `_complete()` coordinate display disable with audio shutdown.
- `msm_dp_display_set_psr()` enters or exits panel self refresh through the display controller.
- `msm_dp_display_debugfs_init()` wires DP debugfs state.

## Control Flow

The header does not implement control flow, but it defines the stable object passed through the modeset path. Probe fills the platform and connector-type fields; component bind fills the DRM device; modeset initialization attaches the connector and bridge; HPD processing updates `link_ready`; bridge atomic callbacks update `power_on`; and audio bridge callbacks rely on the audio signaling helpers.

## Dependencies

The header includes `dp_panel.h` for `struct msm_dp_display_mode` dependencies and `disp/msm_disp_snapshot.h` for snapshot-related declarations used by DP code. It also relies on DRM core types through included headers from the source files that include it.

## Integration Points

- `dp_drm.h` embeds `struct msm_dp *` in `struct msm_dp_bridge`.
- `dp_display.c` stores `struct msm_dp` inside a private container and recovers private state with `container_of()`.
- MSM KMS stores pointers to this object in its DP array after component bind.
- Audio helpers attach to `msm_dp_audio` and use `audio_enabled` to decide whether display teardown must wait for audio completion.
- Bridge and connector helpers use `connector_type`, `is_edp`, `internal_hpd`, and `link_ready` to select DP versus eDP behavior.

## Risks

- `struct msm_dp` is shared across modules but embedded in a private allocation; callers must not allocate or free it independently.
- State fields such as `link_ready`, `power_on`, and `audio_enabled` are synchronization-sensitive and are mostly protected by private locks in `dp_display.c`, not by this interface.
- Adding fields here grows the cross-module contract and can tempt callers to bypass the existing display helper functions.
- The `is_edp` and `internal_hpd` flags drive materially different bridge behavior, so stale initialization can misroute HPD handling.

## Test/Build Signals

- Compilation verifies that all public users agree on `struct msm_dp` layout and function prototypes.
- Runtime checks include DP connector detection reflecting `link_ready`, eDP self-refresh honoring `psr_supported`, and audio disable waiting only when `audio_enabled` was set.
- Mode validation code in both DP and eDP paths should consistently use `DP_MAX_PIXEL_CLK_KHZ`.
