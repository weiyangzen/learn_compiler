# Research: sources/linux/include/media/v4l2-rect.h

## Purpose
`v4l2-rect.h` provides inline geometry helpers for `struct v4l2_rect`. They support common size clamping, boundary mapping, equality tests, intersection, scaling, overlap checks, and enclosure checks used by crop/compose/selection code.

## Important APIs/Data Structures
All helpers operate on `struct v4l2_rect` from `linux/videodev2.h`. APIs are `v4l2_rect_set_size_to()`, `v4l2_rect_set_min_size()`, `v4l2_rect_set_max_size()`, `v4l2_rect_map_inside()`, `v4l2_rect_same_size()`, `v4l2_rect_same_position()`, `v4l2_rect_equal()`, `v4l2_rect_intersect()`, `v4l2_rect_scale()`, `v4l2_rect_overlap()`, and `v4l2_rect_enclosed()`.

## Control Flow
These are pure inline operations. Callers pass rectangles by pointer, and most mutating helpers adjust the first rectangle in place. Intersection writes the overlap into the output rectangle. Scaling maps a rectangle from one coordinate space into another and forces scaled left and width to even values.

## Dependencies
The header includes `linux/videodev2.h` and uses kernel `min()`/`max()` helpers through normal kernel include context.

## Integration Points
It is useful in V4L2 selection, crop, compose, scaler, sensor windowing, and format negotiation code. It complements ioctl selection callbacks declared in `v4l2-ioctl.h`.

## Risks
`v4l2_rect_scale()` returns a zero rectangle if the source width or height is zero. Horizontal scaling masks left and width to even values, which can change exact mathematical results. Arithmetic uses signed ints from `v4l2_rect`, so callers should avoid overflow with extreme coordinates or dimensions. `v4l2_rect_map_inside()` first clamps size before moving position.

## Test/Build Signals
Tests should cover boundary clamping, rectangles larger than boundaries, non-overlap and edge-touch cases, zero-width/height scaling input, even alignment after scaling, full containment, partial intersection, and equality predicates for position and size independently.
