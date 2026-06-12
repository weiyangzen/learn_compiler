# Research: sources/linux/drivers/gpu/drm/exynos/exynos_drm_drv.h

## Purpose
This header defines the central Exynos DRM private types, display abstractions, plane configuration, CRTC callback interface, DMA helpers, feature stubs, and external platform-driver declarations used across the Exynos DRM subsystem.

## Important APIs/data structures
- `enum exynos_drm_output_type` identifies LCD, HDMI, VIDI, and no-output CRTCs.
- `struct exynos_drm_plane_state`, `struct exynos_drm_plane`, and `struct exynos_drm_plane_config` describe plane state, hardware index, formats, type, z-position, and capabilities.
- `struct exynos_drm_crtc_ops` is the controller-specific callback table consumed by `exynos_drm_crtc.c`.
- `struct exynos_drm_crtc` embeds `struct drm_crtc` and stores type, ops, controller context, optional pipe clock, and command-mode flag.
- `struct drm_exynos_file_private` stores per-file G2D lists.
- `struct exynos_drm_private` stores shared devices, IOMMU mapping, and atomic-commit wait state.
- DMA registration prototypes and feature stubs define compile-time behavior for optional DPI and FIMC support.

## Control flow
The header has inline helpers only. `exynos_drm_pipe_clk_enable()` conditionally invokes a pipe clock callback. `to_dma_dev()` and `is_drm_iommu_supported()` read the DRM private state. Optional feature blocks either declare real functions or provide no-op/`-ENODEV` stubs depending on configuration.

## Dependencies
It includes Linux module support plus DRM CRTC, device, and plane headers. It depends on external Exynos driver units to define platform drivers named in the extern declarations.

## Integration points
Almost every listed Exynos DRM file includes this header. Display controllers implement `exynos_drm_crtc_ops`; planes use the plane state/config structs; GEM and fb code use `MAX_FB_BUFFER`; DMA and GEM use the private state helpers; the master driver uses platform-driver declarations and optional stubs.

## Risks
The header is a high-coupling point: changing struct layout, constants such as `MAX_CRTC`/`MAX_PLANE`/`MAX_FB_BUFFER`, or callback signatures affects many drivers. `is_drm_iommu_supported()` treats any non-null mapping as support, so private-state initialization order must be correct before GEM or framebuffer validation.

## Test/build signals
Compile coverage across all Exynos DRM configurations is the key signal. Runtime signals include correct plane capability behavior, CRTC callback dispatch, per-file G2D cleanup, and DMA helper behavior matching IOMMU configuration.
