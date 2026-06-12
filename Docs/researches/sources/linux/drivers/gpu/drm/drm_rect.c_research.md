# Research: sources/linux/drivers/gpu/drm/drm_rect.c

## Purpose

This file provides rectangle geometry helpers for DRM modesetting and plane code. It covers intersection, scaled clipping, scaling-factor calculation, debug printing, and coordinate rotation/inverse rotation.

## Important APIs/Data Structures

All helpers operate on `struct drm_rect`, whose coordinates may be integer or 16.16 fixed point depending on caller convention. Exported functions are `drm_rect_intersect()`, `drm_rect_clip_scaled()`, `drm_rect_calc_hscale()`, `drm_rect_calc_vscale()`, `drm_rect_debug_print()`, `drm_rect_rotate()`, and `drm_rect_rotate_inv()`.

## Control Flow

Intersection clamps `r1` to the overlap with `r2` and returns visibility. Scaled clipping adjusts destination edges against a clip rectangle and proportionally adjusts source edges using `clip_scaled()` so the source-to-destination scale stays consistent.

Scale calculation computes source size divided by destination size, rounding pessimistically around the 1.0 fixed-point boundary, then checks caller-supplied min/max limits. Rotation first applies optional reflection, then handles 0/90/180/270-degree transforms; inverse rotation applies the reverse order so a rotate plus inverse returns the original rectangle.

## Dependencies

The file depends on DRM mode rotation/reflection flags, rectangle macros from `drm_rect.h`, DRM debug printing macros, and kernel math helpers such as `DIV_ROUND_UP`, `DIV_ROUND_DOWN_ULL`, and `mul_u32_u32`.

## Integration Points

Plane atomic checks and display pipeline code use these helpers when clipping source/destination rectangles, checking scaler limits, and transforming coordinates for rotation or reflection. Debug output integrates with KMS debug logging.

## Risks

Callers must pass coordinates in the expected units; mixing integer and fixed-point rectangles gives incorrect scale/clipping results. Scale helpers return `0` when destination size is zero and `-ERANGE` for out-of-limit scale, so callers must distinguish empty rectangles from valid scaling. Rotation dimensions must match the untransformed coordinate space.

## Test/Build Signals

Unit-style tests should cover visible/invisible intersections, all four clip sides with upscaling and downscaling, min/max scale failures, fixed-point debug formatting, all rotation angles, reflections, and rotate/inverse round trips.
