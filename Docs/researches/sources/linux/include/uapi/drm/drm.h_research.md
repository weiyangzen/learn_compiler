# Research: sources/linux/include/uapi/drm/drm.h

## Purpose
This header defines the core Direct Rendering Manager userspace ABI. It provides common DRM types, legacy and modern ioctl argument structures, capability queries, PRIME dma-buf sharing, sync object APIs, KMS ioctl numbers, driver-command ranges, event formats, and compatibility typedefs.

## Important APIs and Data Structures
Foundational structs include `drm_version`, `drm_unique`, `drm_map`, `drm_client`, `drm_stats`, `drm_lock`, DMA buffer descriptors, context/drawable structs, AGP/scatter-gather structs, and `union drm_wait_vblank`. Modern shared objects include `drm_gem_close`, `drm_gem_flink`, `drm_gem_open`, `drm_gem_change_handle`, `drm_prime_handle`, syncobj create/destroy/handle/wait/transfer/eventfd/array structs, CRTC sequence structs, and `drm_set_client_name`.

Capability constants include dumb-buffer support, PRIME import/export, timestamp behavior, async page flip support, cursor dimensions, modifiers, syncobj and timeline support, and atomic async page flip. Client capabilities include stereo 3D, universal planes, atomic, aspect ratio, writeback connectors, cursor hotspot, and plane color pipeline.

## Control Flow
The runtime model is ioctl and event driven. Userspace opens a DRM device, queries version/capabilities, sets client capabilities, creates or imports GEM objects, optionally uses mode-setting ioctls from `drm_mode.h`, submits driver-specific ioctls from the `DRM_COMMAND_BASE` range, waits on sync objects or vblank/CRTC sequence events, and reads `struct drm_event` records from the DRM fd.

## Dependencies
For Linux userspace and kernel builds it includes `linux/types.h` and `asm/ioctl.h`; BSD fallback typedefs are provided for fixed-width types and ioctl encoding. It includes `drm_mode.h` before declaring KMS ioctl numbers. It also uses `O_RDWR` and `O_CLOEXEC` aliases for DRM open flags.

## Integration Points
Every DRM driver-specific UAPI header in this work item includes `drm.h`. Libdrm, Mesa, compositor/display servers, GPU runtimes, IGT tests, KMS applications, and PRIME/dma-buf users consume these definitions. Kernel DRM core dispatches the generic ioctl numbers and reserves `0x40` through `0x9f` for driver-specific commands.

## Risks
This is a central ABI file with many legacy contracts. Struct layout, ioctl numbers, event formats, and command ranges cannot be changed incompatibly. GEM handle lifetime is subtle: imports can return an existing handle, `GETFB2` can return fresh handles, and userspace must avoid leaks or double closes. Syncobj wait semantics, timeline points, absolute timeouts, and eventfd registration require careful userspace handling.

## Test and Build Signals
Signals include UAPI header installation, libdrm and Mesa builds, IGT core DRM/KMS tests, syncobj and timeline tests, PRIME import/export tests, dumb-buffer tests, vblank/event tests, mode-setting tests through `drm_mode.h`, and compat ioctl layout checks.
