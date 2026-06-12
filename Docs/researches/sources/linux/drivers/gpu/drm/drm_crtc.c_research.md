# Research: sources/linux/drivers/gpu/drm/drm_crtc.c

## Purpose
`drm_crtc.c` implements core CRTC lifecycle, registration, legacy GETCRTC/SETCRTC ioctl handling, CRTC fences, viewport validation, and standard CRTC properties. A CRTC models the display pipeline that blends planes, applies a mode, and feeds encoders/connectors.

## Important APIs/Data Structures
- Lookup/lifecycle: `drm_crtc_from_index()`, `drm_crtc_init_with_planes()`, `drmm_crtc_init_with_planes()`, `__drmm_crtc_alloc_with_planes()`, `drm_crtc_cleanup()`.
- Registration: `drm_crtc_register_all()`, `drm_crtc_unregister_all()`, with debugfs and driver late/early hooks.
- Legacy ioctls: `drm_mode_getcrtc()` and `drm_mode_setcrtc()`.
- Legacy config helper: `drm_mode_set_config_internal()` wraps `set_config` with framebuffer refcount handling.
- Properties/helpers: `drm_crtc_create_scaling_filter_property()`, `drm_crtc_create_sharpness_strength_property()`, `drm_crtc_in_clone_mode()`.
- Fence support uses `struct dma_fence`, CRTC fence context/seqno, and timeline names.

## Control Flow
Initialization validates plane types and atomic state callbacks, allocates a mode object ID, names the CRTC, assigns an index, links primary/cursor planes, initializes CRC state, and attaches atomic properties when supported. SETCRTC validates feature support, coordinates, leases, framebuffer lookup, mode conversion, aspect-ratio permissions, plane format support, viewport bounds, and connector IDs before calling atomic or legacy `set_config`. Cleanup reverses object registration, list membership, CRC/fence-related allocations, gamma storage, lock state, atomic state, and name allocation.

## Dependencies
The file depends on DRM planes, framebuffers, modes, EDID mode conversion, auth/lease checks, atomic/modeset locks, debugfs CRC, dma-fence, managed resources, and internal DRM declarations.

## Integration Points
Drivers call CRTC init helpers while constructing KMS objects and provide `drm_crtc_funcs` callbacks such as `destroy`, `set_config`, and atomic state duplication/destruction. Ioctl dispatch routes userspace GETCRTC/SETCRTC requests here. Debugfs registration routes through `drm_debugfs_crtc_add()` and CRC setup.

## Risks
Legacy and atomic modeset semantics differ; this file warns when legacy-only helpers are used with atomic drivers. SETCRTC has many reference and locking edges around framebuffer and connector arrays. CRTC indices are limited to 32 because masks use 32-bit bitfields. Managed init forbids a destroy hook, while unmanaged init requires one.

## Test/Build Signals
Tests should cover managed and unmanaged init/cleanup, SETCRTC disable and enable paths, invalid framebuffer/mode/connector IDs, viewport bounds with rotation, aspect-ratio filtering, format validation, debugfs registration hooks, and fence creation naming.
