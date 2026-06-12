# Research: sources/linux/drivers/gpu/drm/qxl/qxl_image.c

## Purpose
This file allocates and initializes QXL image objects and data chunks used by drawable copy commands.

## Important APIs/data structures
- `struct qxl_drm_image` owns an image BO and a list of chunk BOs.
- `struct qxl_drm_chunk` links chunk BOs.
- `qxl_image_alloc_objects()` allocates the image BO and one data chunk BO sized for `stride * height`.
- `qxl_image_init()` offsets source data by x/y and fills protocol image metadata plus bitmap bytes.
- `qxl_image_free_objects()` unreferences allocated BOs and frees wrapper allocations.

## Control flow
Allocation creates wrapper structures, reserves BOs through `qxl_alloc_bo_reserved()`, and links chunks into the release. Initialization maps the chunk page by page, copies source image data either as one linear block or row by row, maps the image BO, fills descriptor and bitmap fields, selects a SPICE bitmap format by depth, points bitmap data at the chunk BO physical address, and unmaps.

## Dependencies
The file depends on QXL release-aware BO allocation, BO atomic mapping helpers, protocol image/chunk structures, and DRM logging.

## Integration points
`qxl_draw.c` calls `qxl_image_alloc_objects()` and `qxl_image_init()` while building dirty framebuffer draw commands. The generated image BO physical address is stored in `qxl_drawable.u.copy.src_bitmap`.

## Risks
The code comments call out missing integer overflow checks and only one data chunk. Supported depths are limited to 1, 24, and 32 bits. The implementation still uses raw `map.vaddr` comments rather than fully abstracted `iosys_map` access.

## Test/build signals
Dirty framebuffer rendering should work for supported formats and fail cleanly on unsupported depths. Large stride and height combinations should be tested for allocation failure and overflow-sensitive paths.
