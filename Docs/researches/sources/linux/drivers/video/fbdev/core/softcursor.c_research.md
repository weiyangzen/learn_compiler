# Research: sources/linux/drivers/video/fbdev/core/softcursor.c

## Purpose
`softcursor.c` implements a generic software cursor for framebuffer consoles when a driver lacks hardware cursor support or rejects a cursor update.

## Important APIs and Data Structures
The exported API is `soft_cursor(struct fb_info *info, struct fb_cursor *cursor)`. It uses `struct fbcon_par` for cached cursor source storage, `struct fb_image` for the image blit submitted to the framebuffer, `cursor->image`, `cursor->mask`, `cursor->rop`, and the framebuffer pixmap scratch buffer.

## Control Flow
The function exits if the framebuffer is not running. It computes source pitch and data size from cursor image dimensions, allocates or resizes `par->cursor_src`, copies the cursor image metadata, obtains an aligned pixmap buffer with `fb_get_buffer_offset()`, builds cursor pixels by XORing or masking image data when enabled, copies original image data when disabled, pads the bitmap into the destination pitch, points the image at the pixmap buffer, and calls `fb_imageblit()`.

## Dependencies
It depends on fbcon-private cursor storage, framebuffer imageblit support, pixmap alignment helpers from `fbmem.c`, slab allocation, and standard memory operations.

## Integration Points
`fbcon.c` and rotated backends call `soft_cursor()` after a driver `fb_cursor()` callback is missing or returns an error. It reuses the same `fb_imageblit()` path as text glyph drawing.

## Risks
The function assumes valid cursor image and mask buffers sized for the image dimensions. Allocation uses `GFP_ATOMIC`, so failures are possible during cursor updates. The pixmap buffer can be shared with other rendering paths and relies on `fb_get_buffer_offset()` synchronization behavior. Cursor rendering quality depends on framebuffer `fb_imageblit()` correctness.

## Test and Build Signals
Runtime signals include visible cursor rendering on drivers without hardware cursor support, correct XOR and COPY cursor modes, successful cursor disable restore, and no cursor drawing while the framebuffer state is suspended or not running.
