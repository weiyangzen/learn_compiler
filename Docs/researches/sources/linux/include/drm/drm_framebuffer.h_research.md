# Research: sources/linux/include/drm/drm_framebuffer.h

## Purpose
`drm_framebuffer.h` defines DRM framebuffer objects, framebuffer callback operations, reference helpers, iteration, and AFBC framebuffer extension metadata.

## Important APIs/Data Structures
`struct drm_framebuffer_funcs` provides `destroy`, `create_handle`, and optional `dirty` callbacks. `struct drm_framebuffer` stores device, mode object base/refcount, creator process name, format, funcs, per-plane pitches and offsets, modifier, dimensions, flags, internal flags, per-file list node, and optional backing GEM objects. `struct drm_afbc_framebuffer` extends framebuffer with AFBC block/alignment/header/size fields. APIs include init, lookup, remove, cleanup, unregister, get/put, read_refcount, assign, framebuffer iterator, and AFBC container helper.

## Control Flow
Framebuffer creation validates format/buffer metadata, initializes the mode object, and attaches it to device and per-file lists. KMS scanout references framebuffers while planes/CRTCs use them. Destruction calls driver `destroy`, which must release backing storage and call `drm_framebuffer_cleanup()`. Dirty callbacks allow userspace or fbdev paths to request flushes.

## Dependencies
It includes bits, ctype, list, scheduler, `drm_fourcc.h`, and `drm_mode_object.h`. It references clip rect, device, file, framebuffer, and GEM object types.

## Integration Points
It integrates with mode config framebuffer lists, GEM framebuffer helpers, file-owned framebuffer cleanup, plane state scanout, dirtyfb IOCTLs, AFBC validation, and legacy GETFB handle creation.

## Risks
Framebuffer references can outlive userspace handles due to asynchronous scanout; drivers must defer backing object release until refcount reaches zero. Offsets are byte offsets, not source x/y positions. Iteration requires `mode_config.fb_lock`. AFBC metadata must match modifier layout requirements.

## Test/Build Signals
Tests should cover framebuffer create/lookup/remove, refcount behavior across async flips, dirty callbacks, GETFB handle creation permissions, multi-plane offsets/pitches, modifier validation, and AFBC metadata initialization.
