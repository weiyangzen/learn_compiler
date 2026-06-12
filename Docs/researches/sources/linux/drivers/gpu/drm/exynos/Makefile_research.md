# Research: sources/linux/drivers/gpu/drm/exynos/Makefile

## Purpose
The Exynos DRM `Makefile` maps Kconfig symbols to the `exynosdrm` composite object and controls which CRTC, encoder, bridge, HDMI, G2D, IPP, and display-processing source files are compiled.

## Important APIs/Data Structures
`exynosdrm-y` defines always-included core objects: driver, CRTC, framebuffer, GEM, plane, and DMA support. Conditional object lines add files based on symbols such as `CONFIG_DRM_EXYNOS5433_DECON`, `CONFIG_DRM_EXYNOS7_DECON`, `CONFIG_DRM_EXYNOS_DP`, and related Exynos display options. `obj-$(CONFIG_DRM_EXYNOS) += exynosdrm.o` emits the final object.

## Control Flow
There is no runtime flow. Kbuild expands the variable assignments during build, appending enabled subdriver objects into the linked `exynosdrm.o`.

## Dependencies
It depends on Kbuild and the Kconfig symbols declared in the adjacent `Kconfig`. Conditional entries assume corresponding source files and symbol dependencies are valid.

## Integration Points
This file ties configuration to implementation. The listed `exynos5433_drm_decon.c`, `exynos7_drm_decon.c`, and `exynos_dp.c` are included only when their Kconfig symbols are enabled.

## Risks
Missing or misspelled object names break enabled builds. Conditional objects must match the platform-driver declarations used by Exynos DRM component binding. Spacing is mostly conventional, but functional behavior depends on exact `CONFIG_*` names.

## Test/Build Signals
Build with `CONFIG_DRM_EXYNOS=y/m` and representative subdriver symbols. Link failures indicate missing symbols or object selection mismatches; unused-source warnings may indicate stale conditional entries.
