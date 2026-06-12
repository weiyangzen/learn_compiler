# Research: sources/linux/drivers/gpu/drm/lima/Kconfig

## Purpose
This Kconfig entry exposes the Lima DRM driver for ARM Mali-400 and Mali-450 GPUs.

## Important APIs/Data Structures
The key symbol is `DRM_LIMA`. It is a tristate depending on `DRM`, `OF`, `COMMON_CLK`, and `MMU`; it selects `DRM_SCHED`, `DRM_GEM_SHMEM_HELPER`, and `PM_DEVFREQ`.

## Control Flow
Kconfig dependency and select resolution controls whether Lima is built, and selected helpers make the DRM scheduler, shmem GEM, and devfreq APIs available to the source files.

## Dependencies
The driver requires device tree discovery, clocks, MMU support, DRM core, DRM scheduler, GEM shmem helpers, and devfreq.

## Integration Points
`sources/linux/drivers/gpu/drm/lima/Makefile` uses `CONFIG_DRM_LIMA` to link the composite Lima module.

## Risks
Missing helper selects would break GEM, scheduler, or devfreq references. Because the driver is render-only, downstream display stacks must not expect KMS support from this option.

## Test/Build Signals
Build with `CONFIG_DRM_LIMA=y/m` should compile and link the Lima composite object. Kconfig tests should verify the symbol is unavailable when required dependencies are missing.
