# Research: sources/linux/drivers/gpu/drm/qxl/qxl_dumb.c

## Purpose
This file implements QXL dumb buffer creation for generic DRM users that need simple scanout buffers.

## Important APIs/data structures
- `qxl_mode_dumb_create()` is the exported DRM dumb-create callback.
- `struct qxl_surface` records width, height, stride, SPICE surface format, and data pointer for the created BO.
- The created `qxl_bo` is marked with `is_dumb = true`.

## Control flow
The function computes pitch and page-aligned size from requested width, height, and bpp. It accepts only 16 bpp and 32 bpp, mapping them to SPICE 565 and xRGB formats. It creates a CPU-domain GEM object with a handle, marks the BO dumb, drops the local object reference, and returns pitch, size, and handle to userspace.

## Dependencies
The file depends on QXL GEM handle creation, QXL BO wrappers, DRM dumb buffer arguments, page alignment, and SPICE surface format constants from the QXL protocol header.

## Integration points
`qxl_drv.c` installs this function as `.dumb_create` in `qxl_driver`. The returned handles are later usable by mapping, framebuffer, and update paths.

## Risks
Pitch and size calculations are simple multiplications without explicit overflow checks. Only 16 and 32 bpp are supported, so other generic dumb-buffer requests fail with `-EINVAL`. The BO is created in CPU domain, then later validation may move or allocate surface state as needed.

## Test/build signals
Userspace dumb-buffer creation should succeed for 16 and 32 bpp and fail for unsupported bpp. Returned pitch and size should be page-aligned and usable for mmap and framebuffer creation.
