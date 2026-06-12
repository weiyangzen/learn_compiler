# Research: sources/linux/tools/perf/trace/beauty/include/uapi/drm/drm.h

## Purpose
This header is a tools-side UAPI copy of the Direct Rendering Manager interface. In this subset, it primarily supplies DRM ioctl command definitions and related structures for perf trace ioctl beautification.

## Important APIs/data structures
The header defines DRM scalar types, many ioctl argument structures, enum types for maps, locks, DMA, vblank, capabilities, and core macros such as `DRM_IOCTL_BASE`, `DRM_IO`, `DRM_IOR`, `DRM_IOW`, `DRM_IOWR`, `DRM_IOCTL_*`, and `DRM_COMMAND_BASE`. Representative structures include `drm_version`, `drm_unique`, `drm_map`, `drm_client`, `drm_lock`, GEM handle structs, mode-setting structs, syncobj structs, and event structs.

## Control flow
There is no runtime control flow. Preprocessor branches choose type definitions and ioctl macro support for kernel, Linux userspace, BSD, and C++ contexts.

## Dependencies
On Linux it depends on `<linux/types.h>` and `<asm/ioctl.h>`. The header is parsed by `drm_ioctl.sh` and included by perf trace beauty generated code.

## Integration points
`drm_ioctl.sh` extracts `DRM_IOCTL_*` definitions from this file to generate the `drm_ioctl_cmds[]` lookup table. Perf trace's ioctl formatter uses that table to print DRM ioctl names.

## Risks
This large UAPI copy must track the kernel and libdrm ABI. Stale definitions result in missing or wrong ioctl names. Driver-private ioctls beyond i915 are not fully represented by this generic header alone.

## Test/build signals
Build success confirms ioctl macros and type definitions are compatible with the tools build. Runtime signal is `perf trace` resolving DRM ioctl command numbers to symbolic names generated from this header.
