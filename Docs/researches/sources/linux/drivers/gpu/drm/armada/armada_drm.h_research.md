# Research: sources/linux/drivers/gpu/drm/armada/armada_drm.h

## Purpose
Defines shared Armada DRM driver state, variant hooks, utility helpers, fbdev conditional integration, and debug/overlay declarations.

## Important APIs/Data Structures
- `armada_updatel()` performs read-modify-write MMIO updates.
- `armada_pitch()` computes 128-byte-aligned framebuffer pitch, including 4bpp special handling.
- `struct armada_variant` abstracts CRTC variant initialization, clock computation, and enable/disable hooks.
- `struct armada_private` embeds `struct drm_device`, CRTC pointers, linear `drm_mm`, property pointers, and optional debugfs root.
- `ARMADA_FBDEV_DRIVER_OPS` conditionally exposes fbdev probe support.

## Control Flow
The header itself has only inline helper execution. Runtime flow is provided by users: `armada_drv.c` allocates `armada_private`, initializes `linear`, and wires driver ops; CRTC and variant files call helper functions and variant hooks.

## Dependencies
- Linux kfifo, IO, workqueue, DRM device, and `drm_mm`.
- Conditional DRM fb helper types.

## Integration Points
- Main driver, CRTC, framebuffer, GEM, debugfs, plane, and overlay files include this header.
- `armada510_ops` is declared here and selected by LCD platform matching.
- The linear memory manager is used by GEM allocation and printed by debugfs.

## Risks
- `armada_updatel()` assumes relaxed MMIO ordering is sufficient for its callers.
- Pitch alignment is userspace-visible through dumb buffer creation and fbdev; changes can break scanout expectations.
- `struct armada_private` is the central cross-file state, so field changes ripple through many components.

## Test/Build Signals
- Build signals include correct conditional fbdev operation expansion and variant symbol resolution.
- Runtime signals include valid pitch allocation, functioning linear GEM allocator, and successful variant hook calls.
