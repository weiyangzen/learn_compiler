# Research: sources/linux/drivers/gpu/drm/qxl/qxl_gem.c

## Purpose
This file implements QXL GEM object lifecycle helpers on top of QXL BO and TTM management.

## Important APIs/data structures
- `qxl_gem_object_create()` allocates a `qxl_bo`, returns its embedded `drm_gem_object`, and tracks it on `qdev->gem.objects`.
- `qxl_gem_object_create_with_handle()` creates a GEM object and userspace handle.
- `qxl_gem_object_free()` evicts any surface state and finalizes the TTM BO.
- `qxl_gem_init()` initializes the GEM object list, and `qxl_gem_fini()` force-deletes remaining objects.

## Control flow
Creation enforces at least page alignment, delegates allocation to `qxl_bo_create()`, then inserts the BO into the GEM tracking list under `qdev->gem.mutex`. Handle creation adds a DRM file handle and either returns the object to the caller or drops the allocation reference. Freeing evicts surfaces before TTM finalization.

## Dependencies
The file depends on DRM GEM handles, QXL BO creation and eviction, TTM finalization, and QXL device state from `qxl_drv.h`.

## Integration points
Ioctl allocation, dumb-buffer creation, monitor object creation, image/draw allocation, and surface allocation all rely on these helpers. Object callbacks are wired in `qxl_object.c`.

## Risks
`qxl_gem_object_create_with_handle()` maps any creation failure to `-ENOMEM`, losing more specific error codes. If `drm_gem_handle_create()` fails, the local object reference is not explicitly dropped in this function, so callers must be reviewed for leak behavior. Open and close hooks are no-ops.

## Test/build signals
GEM allocation ioctls, dumb create, and framebuffer creation should create list-tracked BOs. Cleanup should produce no `Userspace still has active objects !` warnings from force-delete during normal close.
