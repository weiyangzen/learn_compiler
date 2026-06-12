# Research: sources/linux/drivers/gpu/drm/tests/drm_rect_test.c

## Purpose
This file tests common DRM rectangle helpers for scaled clipping, intersection, scale calculation, rotation, and inverse rotation. It focuses on geometry edge cases that affect plane clipping and composition.

## Important APIs/data structures
- `drm_rect_compare()` compares rectangle origin plus width/height.
- Direct tests exercise `drm_rect_clip_scaled()` for zero destination size, unclipped cases, clipped 1:1/2:1/1:2 scaling, and signed-versus-unsigned edge behavior.
- `struct drm_rect_intersect_case`, `struct drm_rect_scale_case`, and `struct drm_rect_rotate_case` parameterize intersection, h/v scale, and rotation cases.
- The suite tests `drm_rect_intersect()`, `drm_rect_calc_hscale()`, `drm_rect_calc_vscale()`, `drm_rect_rotate()`, and `drm_rect_rotate_inv()`.

## Control flow
Non-parameterized clip tests initialize source, destination, and clip rectangles, call `drm_rect_clip_scaled()`, and assert visibility plus final geometry. Parameterized intersection tests copy `r1`, intersect it with `r2`, then compare visibility and resulting rectangle. Scale tests call horizontal and vertical scale calculators on the same cases. Rotation tests rotate a rectangle into expected coordinates and inverse-rotate the expected rectangle back to the original.

## Dependencies
The file depends on KUnit, DRM rectangle helpers, DRM mode rotation/reflection flags, string helpers for parameter descriptions, and errno values for scale failures.

## Integration points
These helpers are used by DRM plane and atomic helper code. The test cases document expected behavior for clipping fully invisible rectangles, zero-size rectangles, touching rectangles, negative dimensions, scale range errors, and rotation/reflection transforms.

## Risks
Several expected rectangles intentionally have zero or negative width/height after intersection, because the helper records mathematical intersection even when not visible. Changing that representation would affect both tests and any callers relying on current post-call coordinates.

## Test/build signals
The KUnit suite name is `drm_rect`. Passing tests signal stable rectangle visibility, clipping, scaling error returns, and forward/inverse transform behavior across representative edge cases.
