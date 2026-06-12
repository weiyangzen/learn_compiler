# Research: sources/linux/drivers/gpu/drm/armada/armada_plane.c

## Purpose
`armada_plane.c` implements Armada primary-plane atomic validation, framebuffer address calculation, register programming, and state allocation.

## Important APIs/Data Structures
- `armada_primary_formats[]` advertises packed YUV and RGB formats for the graphics plane.
- `armada_drm_plane_calc()` converts DRM source coordinates and framebuffer offsets into up to three plane addresses and pitches, with field-1 addresses/pitch doubling for interlaced scanout.
- `armada_drm_plane_atomic_check()` validates scaling/visibility and fills `struct armada_plane_state`.
- Primary update/disable helpers queue writes for graphics size, position, pitch, addresses, format, smoothing, enable, and SRAM power state.

## Control Flow
Atomic check computes cached hardware fields. Atomic update compares old and new state, queues only changed registers, and advances the CRTC register queue index. Disable clears `CFG_GRA_ENA` and powers down graphics-related SRAM/FIFOs.

## Dependencies
It depends on DRM atomic helpers, Armada framebuffer/GEM helpers for device addresses and formats, `armada_hw.h` register definitions, and CRTC register queue helpers.

## Integration Points
`armada_drm_primary_plane_init()` registers the primary plane with DRM and attaches helper callbacks. The shared calculation/check functions are also consumed by overlay-plane code.

## Risks
Interlaced modes require even destination Y coordinates. Address and pitch calculations rely on framebuffer metadata and format subsampling; mistakes can scan out wrong memory. Queued register updates must remain synchronized with CRTC commit flushing.

## Test/Build Signals
Build the Armada DRM driver and test primary scanout with RGB/YUV formats, framebuffer flips, horizontal scaling, interlaced modes, and disable/enable transitions.
