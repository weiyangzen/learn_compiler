# Research: sources/linux/drivers/gpu/drm/vgem/vgem_drv.h

## Purpose
Declares VGEM per-file fence state and fence ioctl lifecycle functions.

## Important APIs/Data Structures
`struct vgem_file` holds an IDR of pending fences and a mutex protecting it. Declared APIs include `vgem_fence_open()`, `vgem_fence_attach_ioctl()`, `vgem_fence_signal_ioctl()`, and `vgem_fence_close()`.

## Control Flow
No executable flow. `vgem_drv.c` calls open/close helpers for each DRM file, and the ioctl table calls attach/signal implementations.

## Dependencies
Includes DRM GEM/cache headers and the UAPI VGEM ioctl definitions from `uapi/drm/vgem_drm.h`.

## Integration Points
Shared between the core VGEM driver and `vgem_fence.c`. `file->driver_priv` is expected to point at this structure.

## Risks
The IDR/mutex lifecycle must be initialized before any fence ioctl and destroyed after all pending fences are signaled. UAPI structure changes must stay synchronized with ioctl implementations.

## Test/Build Signals
Compile validates function prototypes and UAPI availability. Runtime signals are successful per-open fence attach/signal/cleanup behavior.
