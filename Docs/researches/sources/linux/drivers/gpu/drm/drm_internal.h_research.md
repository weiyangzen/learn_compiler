# Research: sources/linux/drivers/gpu/drm/drm_internal.h

## Purpose

`drm_internal.h` is the private declaration hub for DRM core implementation files. It exposes internal prototypes, small helper macros, and configuration-dependent stubs that allow DRM core objects to call each other without making these symbols part of the public driver-facing API.

## Important APIs/Data Structures

The file defines DRM interface version constants `DRM_IF_MAJOR`, `DRM_IF_MINOR`, and `DRM_IF_VERSION()`. It forward-declares core DRM types such as `struct drm_connector`, `struct drm_crtc`, `struct drm_framebuffer`, `struct drm_gem_object`, `struct drm_master`, `struct drm_minor`, and `struct drm_vblank_crtc`.

Important declarations cover DRM file management (`drm_global_mutex`, `drm_file_alloc()`, `drm_file_free()`), PCI bus IDs (`drm_pci_set_busid()` or a stub), PRIME handle/fd helpers, managed resource release, vblank internals, vblank work, ioctl handlers, authentication/master functions, sysfs hooks, GEM internals, debugfs hooks, syncobj ioctls, and framebuffer debug/printing.

The header provides config stubs for optional subsystems: client debugfs, client sysrq, PCI bus ID support, and debugfs registration/removal paths.

## Control Flow

This header does not execute runtime control flow by itself. Its control-flow role is compile-time selection. When optional kernel features are enabled, prototypes are exposed for real implementation files. When features are disabled, inline no-op stubs or error stubs are compiled instead.

The `drm_vblank_passed()` inline helper performs sequence comparison by subtracting the reference from the sequence and checking against a 24-bit half range. The vblank worker helpers call `kthread_flush_worker()` or conditionally destroy a worker.

## Dependencies

The header includes `linux/kthread.h`, `linux/types.h`, `drm/drm_ioctl.h`, and `drm/drm_vblank.h`. Its declarations rely on DRM core implementation files providing the actual symbols and on Kconfig symbols such as `CONFIG_DRM_CLIENT`, `CONFIG_MAGIC_SYSRQ`, `CONFIG_PCI`, and `CONFIG_DEBUG_FS`.

## Integration Points

`drm_ioctl.c` uses the interface version constants, PCI bus ID hook, GEM ioctl prototypes, PRIME prototypes, syncobj prototypes, vblank ioctl prototypes, master/auth prototypes, and mode-setting related helpers declared here. `drm_ioc32.c` uses `drm_version`, `drm_getunique`, `drm_getclient`, `drm_wait_vblank_ioctl`, and mode addfb2 declarations through this internal interface.

Other DRM core files include this header to avoid public exposure of cross-file glue, especially sysfs/debugfs/GEM/vblank/master routines that are implementation details of the DRM core.

## Risks

Because this is a private dependency hub, stale prototypes or mismatched conditional stubs can create build failures only under specific Kconfig combinations. Returning `-EINVAL` from the non-PCI `drm_pci_set_busid()` stub is intentional but can surface if bus-id logic is called unexpectedly on non-PCI builds.

Adding declarations here can also blur layering if functionality should instead be public in a DRM header or remain private to one compilation unit.

## Test/Build Signals

Build signals are primarily matrix-based: compile DRM with and without `CONFIG_PCI`, `CONFIG_DEBUG_FS`, `CONFIG_DRM_CLIENT`, and `CONFIG_MAGIC_SYSRQ`. Link success confirms matching implementation symbols. `drm_ioctl.c` and `drm_ioc32.c` are good consumers for detecting interface version, ioctl, and PCI bus ID declaration regressions.
