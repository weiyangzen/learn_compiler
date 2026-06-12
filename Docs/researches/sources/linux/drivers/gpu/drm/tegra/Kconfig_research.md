# Research: sources/linux/drivers/gpu/drm/tegra/Kconfig

## Purpose
This Kconfig file defines the NVIDIA Tegra DRM driver option and its debug/staging suboptions.

## Important APIs/Data Structures
Primary symbol `DRM_TEGRA` is a tristate for the `tegra-drm` module. It selects display, bridge, DP, HDMI, MIPI DSI, panel, KMS, host1x, interconnect, IOMMU IOVA, and optional audio/CEC-related helper symbols. Subsymbols are `DRM_TEGRA_DEBUG` and `DRM_TEGRA_STAGING`.

## Control Flow
Configuration is available when Tegra architecture or COMPILE_TEST, common clock, DRM, and OF are enabled. The debug and staging options appear only inside `if DRM_TEGRA`; staging additionally depends on `STAGING`.

## Dependencies
The driver depends on OF descriptions, common clock support, DRM core, and host1x infrastructure. Optional selects tie HDMI audio and CEC integration to existing sound/CEC symbols.

## Integration Points
This file controls whether all object files in `drivers/gpu/drm/tegra` are built. It also ensures supporting DRM display helper libraries and host1x are selected for the Makefile's composite module.

## Risks
Because the symbol selects many helpers, dependency mismatches can surface as build failures in broad configurations. Enabling `DRM_TEGRA_STAGING` exposes a userspace-facing HOST1X interface and is intentionally gated behind `STAGING`.

## Test/Build Signals
Build signals include Tegra defconfig, allmodconfig, and COMPILE_TEST builds with debug and staging toggles. The resulting module should be named `tegra-drm`.
