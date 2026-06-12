# Research: sources/linux/drivers/gpu/drm/exynos/exynos_dp.c

## Purpose
`exynos_dp.c` is the Samsung-specific wrapper around the Analogix DisplayPort bridge driver. It integrates an Exynos DRM encoder with panel/bridge discovery, CRTC pipe clock control, mode provisioning, runtime PM, and component binding.

## Important APIs/Data Structures
`struct exynos_dp_device` contains the DRM encoder, optional connector, optional downstream bridge, DRM/device pointers, fallback videomode, Analogix DP handle, and `analogix_dp_plat_data`. Key functions include `exynos_dp_probe()`, `exynos_dp_bind()`, `exynos_dp_unbind()`, `exynos_dp_poweron()`, `exynos_dp_poweroff()`, `exynos_dp_get_modes()`, and `exynos_dp_bridge_attach()`.

## Control Flow
Probe allocates context, stores temporary platform drvdata, supports legacy `panel` phandle lookup, otherwise uses `drm_of_find_panel_or_bridge()`, fills Analogix platform callbacks, probes the Analogix core, and adds a component. Bind parses a fallback videomode if there is no panel or bridge, creates a simple TMDS encoder, sets helper funcs, assigns possible Exynos LCD CRTCs, stores encoder in platform data, and calls `analogix_dp_bind()`. Power callbacks enable/disable the Exynos CRTC pipe clock through the attached encoder CRTC.

## Dependencies
It depends on the Analogix DP bridge driver, DRM bridge/panel/OF helpers, Exynos DRM CRTC helpers, component framework, OF graph/panel parsing, and runtime PM.

## Integration Points
Included under `DRM_EXYNOS_DP`; Kconfig also selects Analogix DP and DP helpers. It connects Exynos CRTC output to a DP panel or bridge and delegates low-level DP behavior to Analogix.

## Risks
Power callbacks require `encoder->crtc`; otherwise they return `-EPERM`. Legacy panel handling and bridge handling set different platform-data fields. Incorrect `skip_connector` or bridge attach ordering can create duplicate or missing connectors.

## Test/Build Signals
Build with `CONFIG_DRM_EXYNOS_DP` and Analogix DP enabled. Runtime signals include successful panel/bridge discovery, encoder possible-CRTC assignment, Analogix bind/unbind, DP suspend/resume, and pipe clock toggling during DP power transitions.
