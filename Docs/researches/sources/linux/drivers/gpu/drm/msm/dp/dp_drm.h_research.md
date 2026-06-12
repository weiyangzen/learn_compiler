# Research: sources/linux/drivers/gpu/drm/msm/dp/dp_drm.h

## Purpose

`dp_drm.h` declares the DRM-facing DP bridge wrapper and the bridge/connector entry points implemented by `dp_drm.c` and `dp_display.c`. It is the local contract between MSM DP display logic and DRM bridge initialization.

## Important APIs/Data Structures

- `struct msm_dp_bridge` embeds a `struct drm_bridge` and the owning `struct msm_dp *`.
- `to_dp_bridge()` recovers the MSM wrapper from a DRM bridge pointer.
- `msm_dp_bridge_init()` creates and attaches the bridge chain.
- `msm_dp_drm_connector_init()` creates the DRM connector over the bridge chain.
- `msm_dp_bridge_atomic_enable()`, `_disable()`, `_post_disable()`, `mode_set()`, `mode_valid()`, `hpd_enable()`, `hpd_disable()`, and `hpd_notify()` are exported so `dp_drm.c` can place common DP callbacks in bridge function tables.

## Control Flow

The header itself contains no executable flow. During modeset initialization, `msm_dp_bridge_init()` allocates a `struct msm_dp_bridge`, installs the appropriate bridge ops, and attaches to the encoder. DRM then calls the declared bridge callbacks during atomic check, mode set, enable, disable, post-disable, HPD enable/disable, and HPD notification.

## Dependencies

The header depends on DRM bridge types, Linux type definitions, MSM driver declarations, and `dp_display.h` for `struct msm_dp`. It assumes users include it only inside the MSM DRM driver where those types are available.

## Integration Points

- `dp_drm.c` owns bridge allocation and connector initialization.
- `dp_display.c` implements most of the common bridge callbacks declared here.
- MSM KMS calls `msm_dp_bridge_init()` and `msm_dp_drm_connector_init()` through `msm_dp_modeset_init()`.
- DRM bridge callbacks use `to_dp_bridge()` to recover the public display object before entering private DP logic.

## Risks

- `to_dp_bridge()` assumes every callback bridge is embedded in `struct msm_dp_bridge`; using it on a downstream bridge would corrupt pointer interpretation.
- The header mixes declarations implemented in two C files, so prototype drift can break bridge-table construction or callback dispatch.
- Bridge callbacks rely on the lifetime of `struct msm_dp` outlasting DRM bridge usage through devm-managed bridge allocation.

## Test/Build Signals

- Compilation checks callback signatures against DRM bridge APIs.
- Runtime smoke coverage is successful bridge creation, encoder attachment, connector creation, and callback dispatch without `container_of()` misuse.
- HPD-enabled external DP and non-HPD eDP paths should both use the same wrapper without changing public layout.
