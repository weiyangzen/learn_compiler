# Research: sources/linux/drivers/gpu/drm/qxl/qxl_draw.c

## Purpose
This file converts framebuffer dirty rectangles into QXL drawable copy commands backed by allocated image and clipping objects.

## Important APIs/data structures
- `alloc_clips()` allocates a BO large enough for `struct qxl_clip_rects` plus clip rectangles.
- `drawable_set_clipping()` maps the clip BO and initializes the QXL clip chunk.
- `alloc_drawable()` and `make_drawable()` allocate and initialize a QXL drawable release.
- `qxl_draw_dirty_fb()` is the exported path from framebuffer dirty handling to command-ring submission.

## Control flow
The dirty path allocates a drawable release, computes the bounding box over clips, allocates clip and image objects, reserves all objects in the release, maps the source BO, copies image data with `qxl_image_init()`, fills drawable copy fields, writes clip rectangles, fences the BOs, and pushes a `QXL_CMD_DRAW` release. Error paths back off reservations and free allocated objects.

## Dependencies
The file depends on DRM framebuffer formats and clip rectangles, QXL image helpers, QXL release helpers, BO mapping helpers, and command ring submission.

## Integration points
`qxl_display.c` calls `qxl_draw_dirty_fb()` from framebuffer `dirty`. The image payload is built by `qxl_image.c`, object mapping comes from `qxl_object.c`, and command submission is handled by `qxl_cmd.c`.

## Risks
The function mutates the first clip rectangle by adding `dumb_shadow_offset` to x coordinates. A TODO notes that fill annotations could use cheaper fill commands but currently always copy image data. Clip-list performance is known to be a concern. The path assumes `num_clips` is nonzero when it first dereferences `clips`.

## Test/build signals
Dirtyfb tests should produce visible updates on the primary surface, including clipped updates and dumb-shadow offsets. Build signals require `qxl_image_init()`, release allocation, BO reserve, and command ring APIs.
