# Research: sources/linux/drivers/gpu/drm/exynos/exynos_drm_vidi.h

## Purpose
`exynos_drm_vidi.h` exposes the optional VIDI connection ioctl hook to the rest of the Exynos DRM driver.

## Important APIs and Data Structures
- When `CONFIG_DRM_EXYNOS_VIDI` is enabled, `vidi_connection_ioctl(struct drm_device *drm_dev, void *data, struct drm_file *file_priv)` is declared.
- When the option is disabled, `vidi_connection_ioctl` is defined as `NULL` so ioctl tables can compile without conditional call-site code.

## Control Flow
The header has no runtime control flow. Its preprocessor branch selects either a real function declaration or a null placeholder based on build configuration.

## Dependencies
The API uses DRM core types `struct drm_device` and `struct drm_file`, and it is meaningful only with the VIDI implementation file and Exynos DRM ioctl wiring.

## Integration Points
The Exynos DRM ioctl table can refer to `vidi_connection_ioctl` regardless of whether VIDI support is built. This keeps VIDI optional while preserving a single integration symbol.

## Risks
The `NULL` macro replacement must be used only in function-pointer contexts. Call sites that unconditionally call `vidi_connection_ioctl` as a function would fail or crash when VIDI is disabled.

## Test and Build Signals
Build both with and without `CONFIG_DRM_EXYNOS_VIDI`. The enabled build should link the real ioctl implementation; the disabled build should keep ioctl registration valid with a null handler.
