# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_platform.c

## Purpose
`nouveau_platform.c` defines the Nouveau platform driver for Tegra GPUs such as GK20A, GM20B, and GP10B.

## Important APIs/Data Structures
The main object is `nouveau_platform_driver`. Static OF match data provides `nvkm_device_tegra_func` settings for IOMMU bit width and power/clock requirements. Probe uses `nouveau_platform_device_create()`, remove uses `nouveau_drm_device_remove()`, and optional PM sleep hooks call GK20A devfreq suspend/resume helpers.

## Control Flow
Probe fetches per-compatible platform data from the device tree match, creates the DRM/NVKM platform device, and returns `PTR_ERR_OR_ZERO()`. Remove retrieves `nouveau_drm` from platform driver data and removes it. PM sleep calls devfreq helpers when configured.

## Dependencies
It depends on platform/OF infrastructure, NVKM Tegra device function data, GK20A devfreq support, and core Nouveau platform creation/removal functions from `nouveau_drv.h`.

## Integration Points
The platform driver binds SOC GPUs into the same `nouveau_drm` lifecycle used by PCI devices, with SOC-specific requirements encoded in match data.

## Risks
Incorrect match data can configure wrong IOMMU width or power/clock requirements. Probe assumes `nouveau_platform_device_create()` stores driver data for remove. PM hooks cover devfreq only, so broader device PM ordering must be handled elsewhere.

## Test/Build Signals
Build with OF/platform Nouveau support. Runtime signals include device-tree match for `nvidia,gk20a`, `nvidia,gm20b`, or `nvidia,gp10b`, successful DRM device creation, and clean devfreq suspend/resume.
