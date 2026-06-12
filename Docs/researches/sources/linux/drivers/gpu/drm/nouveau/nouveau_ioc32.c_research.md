# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_ioc32.c

## Purpose
`nouveau_ioc32.c` implements 32-bit ioctl compatibility dispatch for Nouveau when a 32-bit process uses a 64-bit kernel.

## Important APIs/Data Structures
The single public function is `nouveau_compat_ioctl(struct file *, unsigned int, unsigned long)`. It uses `DRM_IOCTL_NR()`, `DRM_COMMAND_BASE`, `drm_compat_ioctl`, and falls back to `nouveau_drm_ioctl()`.

## Control Flow
If an ioctl number is below `DRM_COMMAND_BASE`, dispatch goes to generic DRM compat handling. Driver-specific compat translation is effectively disabled by `#if 0`; therefore Nouveau command ioctls call the normal Nouveau DRM ioctl handler.

## Dependencies
It depends on Linux compat support, DRM ioctl helpers, and `nouveau_ioctl.h` for the normal Nouveau ioctl prototype.

## Integration Points
The file plugs into the DRM file operations compat ioctl path. It relies on Nouveau UAPI structs either being compat-safe or handled by the normal ioctl path.

## Risks
The disabled per-command compat table means pointer-sized UAPI layout differences would not be translated here. Any future ioctl with incompatible 32/64-bit layout needs explicit handling.

## Test/Build Signals
Build signals require compat and DRM ioctl headers. Runtime signals are successful legacy Nouveau ioctls from 32-bit userspace on a 64-bit kernel and fallback to `drm_compat_ioctl` for core DRM commands.
