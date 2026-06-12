# Research: sources/linux/drivers/gpu/drm/exynos/exynos_drm_plane.h

## Purpose
`exynos_drm_plane.h` declares the common Exynos DRM plane initialization entry point used by individual Exynos display engines.

## Important APIs and Data Structures
- `exynos_plane_init(struct drm_device *dev, struct exynos_drm_plane *exynos_plane, unsigned int index, const struct exynos_drm_plane_config *config)` initializes a DRM universal plane and attaches Exynos-specific state and properties.
- The declaration relies on Exynos private types defined elsewhere, primarily `struct exynos_drm_plane` and `struct exynos_drm_plane_config`.

## Control Flow
The header has no runtime control flow. It exposes the function implemented in `exynos_drm_plane.c` so display blocks can initialize their primary, overlay, cursor, or video processor planes during component bind.

## Dependencies
The header assumes callers include or otherwise know the DRM and Exynos private type definitions. It is consumed by display drivers such as mixer and VIDI.

## Integration Points
This is the narrow API boundary between generic Exynos plane setup and hardware-specific CRTC implementations. Callers pass format lists, plane type, z-position, and capability flags through `struct exynos_drm_plane_config`.

## Risks
The header does not include its own forward declarations or include guards beyond the file-level SPDX/comment block, so consumers must include it in a context where all parameter types are visible. Signature drift between this declaration and the implementation would break Exynos display builds.

## Test and Build Signals
Compilation of Exynos display drivers is the main signal. Linkage failures around `exynos_plane_init` or type visibility errors in mixer/VIDI would point to this header/API boundary.
