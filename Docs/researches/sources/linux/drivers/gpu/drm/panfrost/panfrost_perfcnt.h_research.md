# Research: sources/linux/drivers/gpu/drm/panfrost/panfrost_perfcnt.h

## Purpose
Declares the Panfrost performance-counter interface shared between the perfcnt implementation, DRM ioctl dispatch, file cleanup, device init/fini, and GPU interrupt handling.

## Important APIs and Data Structures
The header exposes completion callbacks `panfrost_perfcnt_sample_done()` and `panfrost_perfcnt_clean_cache_done()`, lifecycle functions `panfrost_perfcnt_init()` and `panfrost_perfcnt_fini()`, file cleanup `panfrost_perfcnt_close()`, and ioctl handlers `panfrost_ioctl_perfcnt_enable()` and `panfrost_ioctl_perfcnt_dump()`. It only forward-uses `struct panfrost_device` through `panfrost_device.h`; private state remains hidden in the C file.

## Control Flow
Callers initialize perfcnt state during device bring-up, route relevant GPU IRQs to the two completion callbacks, use ioctl handlers for userspace requests, call close on file release, and disable hardware in fini. The header itself has no executable flow.

## Dependencies
Depends on `panfrost_device.h` for the device type and DRM declarations available through included Panfrost headers. The ioctl prototypes depend on DRM core types `struct drm_device` and `struct drm_file`.

## Integration Points
Used by Panfrost driver and job/GPU interrupt code to coordinate perf-counter sampling. It defines the narrow module boundary so other Panfrost code need not know the private `struct panfrost_perfcnt` layout.

## Risks
The header exposes callbacks that assume `pfdev->perfcnt` is initialized and the hardware interrupt source is valid. Ordering between init, IRQ enabling, and fini is therefore a driver-level contract outside this header.

## Test and Build Signals
Build success shows the declarations match the C implementation and ioctl table use. Runtime validation comes from successful perfcnt ioctls and IRQ completion paths in `panfrost_perfcnt.c`.
