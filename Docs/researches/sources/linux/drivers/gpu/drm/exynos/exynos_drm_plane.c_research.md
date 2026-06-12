# Research: sources/linux/drivers/gpu/drm/exynos/exynos_drm_plane.c

## Purpose
`exynos_drm_plane.c` implements the common DRM plane glue used by Exynos display controllers. It converts DRM atomic plane state into `exynos_drm_plane_state`, clips source and CRTC rectangles against the active mode, validates Exynos-specific plane capabilities, creates standard DRM plane properties, and delegates hardware programming to the owning Exynos CRTC.

## Important APIs and Data Structures
- `exynos_plane_init()` is the exported initializer used by CRTC/display drivers to create a universal DRM plane.
- `struct exynos_drm_plane` wraps `struct drm_plane`, an index, and a static `struct exynos_drm_plane_config`.
- `struct exynos_drm_plane_state` extends `drm_plane_state` with clipped `src` and `crtc` rectangles plus fixed-point horizontal/vertical ratios.
- `exynos_plane_funcs` supplies core plane funcs: atomic update/disable helpers, cleanup, reset, duplicate, and destroy state.
- `plane_helper_funcs` supplies Exynos atomic check/update/disable callbacks.

## Control Flow
`exynos_plane_init()` calls `drm_universal_plane_init()`, attaches helper callbacks, records the plane index/config, and creates zpos, blend-mode, or alpha properties according to capability bits. During atomic check, `exynos_plane_atomic_check()` skips disabled planes, calls `exynos_plane_mode_set()` to compute clipped rectangles and scaling ratios, then validates framebuffer modifiers and scaling constraints. During atomic update or disable, the helper locates the owning `exynos_drm_crtc` and calls `update_plane` or `disable_plane` in the CRTC ops table.

## Dependencies
This file depends on DRM atomic helpers, blend properties, framebuffers, Exynos framebuffer DMA helpers, Exynos plane/CRTC private structures, and Exynos capability flags such as `EXYNOS_DRM_PLANE_CAP_SCALE`, `EXYNOS_DRM_PLANE_CAP_DOUBLE`, `EXYNOS_DRM_PLANE_CAP_TILE`, `EXYNOS_DRM_PLANE_CAP_ZPOS`, `EXYNOS_DRM_PLANE_CAP_PIX_BLEND`, and `EXYNOS_DRM_PLANE_CAP_WIN_BLEND`.

## Integration Points
Display engines such as mixer and VIDI call `exynos_plane_init()` with per-window format and capability tables. Their CRTC ops receive the already-normalized Exynos plane state and are responsible for writing device registers. The file also integrates with DRM atomic property handling by exposing z-position, pixel blend mode, and window alpha only when hardware config says they are supported.

## Risks
The clipping and ratio math uses integer fixed-point operations and assumes nonzero destination sizes supplied by the DRM atomic helpers. Capability validation is strict: tiled modifiers require an explicit tile capability, and scaling is rejected unless exact 1:1 or supported 2x-upscale ratios match hardware flags. A CRTC with missing plane ops silently leaves hardware unprogrammed.

## Test and Build Signals
Useful build coverage comes from `CONFIG_DRM_EXYNOS` and display engines that instantiate Exynos planes. Runtime signals include atomic modeset failures with `-ENOTSUPP`, KMS debug logs for clipped offsets/sizes, and visible failures in plane scaling, z-order, alpha blending, or tiled framebuffer presentation.
