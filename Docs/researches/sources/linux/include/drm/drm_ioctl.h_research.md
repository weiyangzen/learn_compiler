# Research: sources/linux/include/drm/drm_ioctl.h

## Purpose
`drm_ioctl.h` declares the DRM ioctl dispatch interface. It defines handler types, command descriptor metadata, permission flags, and the exported core entry points used by DRM file operations and in-kernel ioctl helpers.

## Important APIs/Data Structures
- `drm_ioctl_t` is the normal DRM ioctl handler signature: DRM device, kernel-copied data pointer, and DRM file.
- `drm_ioctl_compat_t` is the compat handler signature for 32-bit userspace layouts.
- `enum drm_ioctl_flags` defines access constraints such as `DRM_AUTH`, `DRM_MASTER`, `DRM_ROOT_ONLY`, and `DRM_RENDER_ALLOW`.
- `struct drm_ioctl_desc` stores a command number, flags, handler pointer, and debug name.
- `DRM_IOCTL_DEF_DRV()` builds driver ioctl table entries indexed relative to `DRM_COMMAND_BASE`.
- Core APIs include `drm_ioctl()`, `drm_ioctl_kernel()`, optional `drm_compat_ioctl`, `drm_ioctl_flags()`, `drm_noop()`, and `drm_invalid_op()`.

## Control Flow
Userspace enters through `drm_ioctl()` from a file operation. The core decodes the ioctl number/type, validates permissions from descriptor flags, copies request data to kernel memory, calls a `drm_ioctl_t`, and copies data back for read/write commands. `drm_ioctl_kernel()` allows kernel callers to invoke a DRM ioctl-style handler directly with explicit flags. Compat dispatch is compiled only when `CONFIG_COMPAT` is enabled.

## Dependencies
The header depends on Linux types and bitops plus `asm/ioctl.h` for `_IOC_NR()` and `_IOC_TYPE()`. It forward-declares `drm_device`, `drm_file`, and `file`.

## Integration Points
Driver private ioctl tables use `DRM_IOCTL_DEF_DRV()`. DRM core file operations use `drm_ioctl` and conditionally assign `drm_compat_ioctl`. Permission flags integrate with render nodes, primary/master node ownership, authentication, and capability checks.

## Risks
Incorrect flags can expose rendering or modeset operations to the wrong node or privilege level. New drivers should avoid compat-only layout fixes by defining stable ioctl structures. Handler code must remember that the core has already copied data in and may copy it back according to ioctl direction bits.

## Test/Build Signals
Build behavior changes under `CONFIG_COMPAT`, where `drm_compat_ioctl` is either declared or defined as `NULL`. Tests should cover ioctl table indexing, permission rejection for unauthenticated/non-master/root-only paths, render-node allow lists, invalid command handling, and kernel-internal ioctl invocation.
