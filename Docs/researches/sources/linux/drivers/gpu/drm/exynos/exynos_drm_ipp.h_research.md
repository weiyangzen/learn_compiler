# Research: sources/linux/drivers/gpu/drm/exynos/exynos_drm_ipp.h

## Purpose
This header defines the internal Exynos IPP framework contract used by common ioctl code and hardware backends such as FIMC and GSC.

## Important APIs/data structures
- `struct exynos_drm_ipp_funcs` defines asynchronous `commit` and optional `abort` callbacks.
- `struct exynos_drm_ipp` stores registered processor metadata, capabilities, formats, sequence, active task, queue, lock, and wait queue.
- `struct exynos_drm_ipp_buffer` stores UAPI buffer/rect, GEM references, DRM format info, and DMA addresses.
- `struct exynos_drm_ipp_task` stores source, destination, transform, alpha, cleanup work, flags, return code, and pending event.
- `struct exynos_drm_ipp_formats` links fourcc/modifier/type to limit arrays.
- Macros `IPP_SRCDST_*`, `IPP_SIZE_LIMIT`, and `IPP_SCALE_LIMIT` simplify backend format/limit tables.
- Public APIs register/unregister IPPs, mark task completion, and expose ioctls or disabled stubs.

## Control flow
The header documents that backend `commit()` must start hardware asynchronously and later call `exynos_drm_ipp_task_done()`. Disabled `CONFIG_DRM_EXYNOS_IPP` builds return zero resources for get-res and `-ENODEV` for other IPP ioctls.

## Dependencies
The structures use DRM device, GEM, workqueue, spinlock, list, wait queue, and Exynos UAPI types supplied by implementation includes. It relies on `MAX_FB_BUFFER` from the Exynos driver header at inclusion sites.

## Integration points
FIMC and GSC fill `struct exynos_drm_ipp` and format tables, then call register/unregister. The main driver installs ioctl functions declared here. The GEM layer is referenced through buffer fields and task setup in `exynos_drm_ipp.c`.

## Risks
Backends must obey the asynchronous completion contract or blocking IPP commits will hang. Format/limit table macros make tables concise but can hide mismatched modifier/type settings. Disabled stubs preserve buildability but change runtime capability discovery.

## Test/build signals
Build enabled and disabled IPP configurations. Runtime signals include resource count behavior, task completion through `exynos_drm_ipp_task_done()`, and backend-specific format/limit reporting.
