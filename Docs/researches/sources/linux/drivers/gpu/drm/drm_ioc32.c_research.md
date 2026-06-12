# Research: sources/linux/drivers/gpu/drm/drm_ioc32.c

## Purpose

`drm_ioc32.c` implements 32-bit compatibility handling for DRM core ioctls on 64-bit kernels. It translates selected 32-bit UAPI structures into native DRM structures, dispatches through the normal DRM ioctl helpers, then copies translated results back to 32-bit userspace.

The file intentionally handles only DRM core ioctls. Driver-private ioctl compatibility is left to drivers when their private ABI cannot be safely handled by the generic path.

## Important APIs/Data Structures

The public entry point is `drm_compat_ioctl()`. Compatibility handlers include `compat_drm_version()`, `compat_drm_getunique()`, `compat_drm_setunique()`, `compat_drm_getclient()`, `compat_drm_getstats()`, `compat_drm_wait_vblank()`, and, on x86, `compat_drm_update_draw()` and `compat_drm_mode_addfb2()`.

The file defines 32-bit ioctl command numbers such as `DRM_IOCTL_VERSION32`, `DRM_IOCTL_GET_UNIQUE32`, `DRM_IOCTL_GET_CLIENT32`, `DRM_IOCTL_WAIT_VBLANK32`, and `DRM_IOCTL_MODE_ADDFB232`. It also defines 32-bit structure forms such as `drm_version32_t`, `drm_unique32_t`, `drm_client32_t`, `drm_stats32_t`, `drm_wait_vblank32_t`, and x86 packed forms for update-draw and addfb2.

`drm_compat_ioctls[]` maps ioctl numbers to compat handler functions and debug names. Missing entries deliberately fall back to `drm_ioctl()`.

## Control Flow

`drm_compat_ioctl()` derives the DRM ioctl number, checks whether a compat handler exists in `drm_compat_ioctls[]`, uses `array_index_nospec()` before indexing, logs the dispatch, and either invokes the compat function or falls back to the normal `drm_ioctl()` path.

Each compat handler copies a 32-bit structure from userspace, constructs the native structure needed by the real DRM core handler, calls `drm_ioctl_kernel()` with the correct permission flags and native function, then copies output fields back. Pointer fields are converted with `compat_ptr()`.

Defunct ioctls are preserved compatibly: SET_UNIQUE returns `-EINVAL`, GET_STATS clears the userspace structure, and UPDATE_DRAW returns success on x86. `compat_drm_wait_vblank()` always copies the reply fields back after calling the native wait-vblank ioctl. The x86 addfb2 path copies fields around the packed 64-bit modifiers and returns the generated framebuffer id.

## Dependencies

The file depends on Linux compat, usercopy, nospec, ratelimit, and export support. DRM dependencies include `drm_device.h`, `drm_file.h`, `drm_print.h`, `drm_crtc_internal.h`, and `drm_internal.h`.

It calls native core handlers declared in the internal header: `drm_version`, `drm_getunique`, `drm_getclient`, `drm_wait_vblank_ioctl`, and `drm_mode_addfb2`, plus the generic `drm_ioctl()` and `drm_ioctl_kernel()` dispatch helpers.

## Integration Points

This file is used as the `compat_ioctl` entry point for DRM file operations. It is tightly integrated with `drm_ioctl.c`: compat handlers avoid duplicating permission and unplug checks by using `drm_ioctl_kernel()`, and generic fallback preserves native dispatch for ioctls whose structures are layout-compatible.

It also integrates with KMS framebuffer creation for 32-bit x86 addfb2 compatibility and with vblank waiting for legacy 32-bit userspace.

## Risks

The main risk is ABI translation drift. Any native UAPI structure layout change that affects 32-bit pointer widths, padding, or packed modifier fields must be reflected here or handled by fallback only when layout-compatible.

Fallback to `drm_ioctl()` assumes many ioctls work without explicit compat translation. That assumption is useful for compatibility but risky for driver-private or badly padded ioctls. Usercopy failures must return `-EFAULT`; permission flags passed to `drm_ioctl_kernel()` must match the native ioctl table or access checks can diverge.

## Test/Build Signals

Build signals include compiling DRM on a 64-bit architecture with compat support and, for x86-specific handlers, with `CONFIG_X86`. Runtime coverage should exercise 32-bit userspace calls for VERSION, GET_UNIQUE, GET_CLIENT, GET_STATS, WAIT_VBLANK, and MODE_ADDFB2. Debug output from `drm_compat_ioctl()` should identify compat dispatch names and returned errors.
