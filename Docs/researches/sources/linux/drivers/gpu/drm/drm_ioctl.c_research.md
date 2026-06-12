# Research: sources/linux/drivers/gpu/drm/drm_ioctl.c

## Purpose

`drm_ioctl.c` implements the core DRM ioctl dispatcher and several legacy/core ioctl handlers. It translates user ioctl buffers into trusted kernel data, enforces DRM permission flags, routes core and driver-private ioctl numbers to handlers, and preserves compatibility behavior for long-standing libdrm and legacy userspace expectations.

## Important APIs/Data Structures

Core handlers in this file include `drm_getunique()`, `drm_getclient()`, `drm_getcap()`, `drm_setclientcap()`, `drm_noop()`, `drm_invalid_op()`, `drm_version()`, `drm_set_client_name()`, `drm_ioctl_kernel()`, `drm_ioctl()`, and `drm_ioctl_flags()`.

The static `drm_ioctls[]` table maps DRM core command numbers to `struct drm_ioctl_desc` entries with command, function, flags, and name. Permission flags include `DRM_ROOT_ONLY`, `DRM_AUTH`, `DRM_MASTER`, and `DRM_RENDER_ALLOW`.

User-facing structures handled here include `struct drm_unique`, `struct drm_client`, `struct drm_stats`, `struct drm_get_cap`, `struct drm_set_client_cap`, `struct drm_set_version`, `struct drm_version`, and `struct drm_set_client_name`.

## Control Flow

Legacy bus-id handling is tied to SET_VERSION. `drm_setversion()` validates interface and driver versions, updates `dev->if_version`, and, for interface minor 1 or later, fills `master->unique` through `drm_set_busid()`. `drm_getunique()` returns only the current master's stored unique string, preserving libdrm open-by-name behavior.

Capability flow separates render-safe capabilities from KMS-only capabilities. `drm_getcap()` returns PRIME, syncobj, and monotonic timestamp information without requiring modeset, then gates display-specific caps on `DRIVER_MODESET`. `drm_setclientcap()` validates KMS and atomic prerequisites before updating per-file capability bits such as stereo, universal planes, atomic, aspect ratio, writeback, cursor hotspot, and plane color pipeline.

`drm_ioctl()` validates the ioctl type, determines whether the command is core or driver-private, uses nospec-safe indexes, computes trusted input/output/kernel structure sizes from both user and registered commands, copies input to a stack buffer or kmalloc buffer, zero-extends trailing kernel data, calls `drm_ioctl_kernel()`, copies output back, and logs invalid commands or failures.

`drm_ioctl_kernel()` updates the file owner PID, rejects unplugged devices, applies `drm_ioctl_permit()`, and invokes the native handler. `drm_ioctl_flags()` exposes core ioctl flags for the vmwgfx layering exception.

## Dependencies

The file depends on Linux export, nospec, PCI/device helpers, and usercopy APIs. DRM dependencies include auth, CRTC/KMS internals, driver feature checks, file ownership, ioctl definitions, printing, `drm_crtc_internal.h`, and `drm_internal.h`.

Its dispatch table references handlers from many DRM core areas: auth/master, vblank, GEM, PRIME, KMS mode resources, framebuffer operations, properties, atomic modeset, syncobj, CRTC sequence, and leasing.

## Integration Points

This is the central file operation for DRM ioctl calls and the native backend used by `drm_ioc32.c` via `drm_ioctl_kernel()`. Driver-private ioctls integrate through `drm_driver.ioctls` and `drm_driver.num_ioctls`, with numbers in the `DRM_COMMAND_BASE` to `DRM_COMMAND_END` range.

The core table integrates with authentication and master state, KMS object management, GEM handle management, PRIME dma-buf import/export, sync object timelines, and lease creation/list/get/revoke ioctls.

## Risks

UAPI compatibility is the dominant risk. The GET_UNIQUE/SET_VERSION behavior is intentionally constrained by historical libdrm behavior. Changing zero-extension, input/output size calculation, permission flags, or no-op/invalid legacy handlers can break existing userspace.

Security-sensitive risks include usercopy bounds, nospec-safe table indexing, permission flag enforcement, render-node restrictions, and ensuring driver-private ioctl definitions have stable extensible structure layouts. `drm_set_client_name()` also validates printable ASCII and NUL length to keep formatted output safe.

## Test/Build Signals

Build signals include successful links against every handler referenced in `drm_ioctls[]`. Runtime signals include debug logs for invalid ioctls and failed return codes. Tests should cover core vs driver-private dispatch, permission denial for root/auth/master/render restrictions, unplugged-device rejection, SET_VERSION/GET_UNIQUE legacy behavior, client capability gating, zero-extension of short user structures, and compat dispatch through `drm_ioc32.c`.
