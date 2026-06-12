# Research: sources/linux/include/drm/drm_rect.h

## Purpose
`drm_rect.h` provides common rectangle utilities for DRM clipping, scaling, rotation, damage, and debug printing.

## Important APIs/Data Structures
`struct drm_rect` stores inclusive start and exclusive end coordinates and must match `struct drm_mode_rect` layout. Macros include `DRM_RECT_INIT`, `DRM_RECT_FMT`, `DRM_RECT_ARG`, `DRM_RECT_FP_FMT`, and `DRM_RECT_FP_ARG`. Inline helpers initialize, resize, translate, downscale, compute width/height, test visibility, equality, fixed-point conversion, and overlap. External helpers perform intersection, scaled clipping, scale calculation, debug printing, rotation, and inverse rotation.

## Control Flow
Most operations mutate a caller-provided rectangle in place. Plane and damage helpers can compute source/destination clipping, derive scale factors, and rotate rectangles based on framebuffer or CRTC dimensions. Fixed-point formatting supports 16.16 plane source rectangles.

## Dependencies
The header depends only on Linux types for fixed-width and bool support.

## Integration Points
It is used by plane state in `drm_plane.h`, atomic damage helpers, scaling validation, and any KMS path that needs consistent coordinate manipulation.

## Risks
Coordinate semantics are easy to misuse: `x2` and `y2` are exclusive, source rectangles may be 16.16 fixed point, and the structure layout must remain compatible with UAPI mode rectangles. Downscale uses integer division and can truncate. Width/height can be non-positive for invisible rectangles.

## Test/Build Signals
Unit-style tests should cover initialization, translations, resizing around center, overlap/intersection, fixed-point conversion/printing, scaled clipping at boundaries, min/max scale rejection, and rotation/inverse rotation round trips.
