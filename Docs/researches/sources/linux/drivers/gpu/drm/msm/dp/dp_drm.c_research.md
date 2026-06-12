# Research: sources/linux/drivers/gpu/drm/msm/dp/dp_drm.c

## Purpose

`dp_drm.c` adapts the MSM DP display implementation to the DRM bridge and bridge-connector frameworks. It defines separate bridge operation tables for external DP and eDP, handles connector detection and mode enumeration for pluggable DP, adds eDP PSR/self-refresh logic, initializes bridge attachment chains, and creates the DRM connector.

## Important APIs/Data Structures

- `struct msm_dp_bridge` wraps `struct drm_bridge` with the owning `struct msm_dp *`.
- `msm_dp_bridge_ops` provides DP bridge callbacks for atomic state, enable/disable/post-disable, mode set/valid, modes, detect, HPD, debugfs, and DP audio prepare/shutdown.
- `msm_edp_bridge_ops` provides eDP-specific atomic callbacks and mode validation without HPD/detect/modes operations.
- `msm_dp_bridge_init()` allocates and attaches the bridge, sets connector type and YUV420 allowance, enables DP bridge ops for external DP, and attaches an optional next bridge.
- `msm_dp_drm_connector_init()` creates a bridge connector and attaches DP subconnector properties for external DP.

## Control Flow

For external DP, DRM detection reads `dp->link_ready`; get-modes calls `msm_dp_display_get_modes()` only when a sink is connected; atomic check rejects modeset operations on an HPD bridge when the physical link is gone; and HPD callbacks are delegated into `dp_display.c`. Bridge audio callbacks point to DP audio helpers so the HDMI audio framework can prepare and shut down DP audio.

For eDP, DRM assumes the panel exists and relies on the downstream panel bridge for modes. Atomic check marks connector state as self-refresh aware when PSR is supported. Atomic disable enters PSR when the new CRTC state requests self refresh, exits PSR when disabling from a PSR state, and otherwise delegates to the common DP disable. Atomic enable exits PSR directly if the old CRTC state was self-refresh active, avoiding a full link re-enable. Atomic post-disable skips full disable while remaining in self refresh.

Bridge initialization selects the DP or eDP operation table, sets bridge type, optionally sets external DP ops including HPD and DP audio, adds the bridge with devm lifetime, attaches it to the encoder without creating a connector, and then attaches `next_bridge` behind it if present. Connector initialization builds a `drm_bridge_connector` over the assembled bridge chain.

## Dependencies

This file depends on DRM atomic helper, bridge, bridge connector, connector, and CRTC state APIs. It depends on `dp_display.h` for display callbacks and state, `dp_audio.h` for DP audio callbacks, and `msm_kms.h`/`msm_drv.h` for MSM display integration.

## Integration Points

- Called from `msm_dp_modeset_init()` in `dp_display.c`.
- External DP HPD and mode acquisition flow back into `msm_dp_bridge_hpd_*()`, `msm_dp_bridge_hpd_notify()`, and `msm_dp_display_get_modes()`.
- eDP self-refresh integrates DRM CRTC self-refresh state with `msm_dp_display_set_psr()`.
- Optional `next_bridge` support lets eDP panel bridges or external bridge chips sit behind the MSM DP bridge.
- `drm_connector_attach_dp_subconnector_property()` exposes DP downstream type for external connectors.

## Risks

- The external DP atomic check returns `-ENOTCONN` when HPD ops are enabled and `link_ready` is false, which avoids crashes but can reject operations if HPD state is stale.
- eDP PSR paths intentionally bypass full enable/disable sequences; incorrect self-refresh state handling can leave the panel in PSR during a real modeset or shutdown.
- Only external DP advertises detect, HPD, modes, and DP audio ops; accidentally enabling those for eDP would conflict with panel-bridge ownership.
- `next_bridge` attach ordering matters because the bridge connector is built from the chain.

## Test/Build Signals

- Build coverage verifies both bridge function tables match DRM callback signatures and audio callbacks are available.
- External DP tests should show connector status following `link_ready`, get-modes returning zero when disconnected, and HPD notifications reaching DRM.
- eDP tests should cover self-refresh entry/exit, display disable while already in PSR, and normal full enable/disable.
- Connector initialization should produce a bridge connector and attach it to the encoder without double-creating connectors.
