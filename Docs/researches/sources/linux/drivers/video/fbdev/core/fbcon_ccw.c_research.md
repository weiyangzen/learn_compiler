# Research: sources/linux/drivers/video/fbdev/core/fbcon_ccw.c

## Purpose
`fbcon_ccw.c` implements fbcon software rendering operations for 270-degree counter-clockwise display rotation. It maps normal VC text coordinates into rotated framebuffer coordinates and registers a `struct fbcon_bitops` backend.

## Important APIs and Data Structures
The backend exports `fbcon_set_bitops_ccw(struct fbcon_par *par)`. Internal operations include `ccw_bmove()`, `ccw_clear()`, `ccw_putcs()`, `ccw_clear_margins()`, `ccw_cursor()`, and `ccw_update_start()`. It uses `struct fb_copyarea`, `struct fb_fillrect`, `struct fb_image`, `struct fb_cursor`, `par->rotated.buf`, `par->cursor_state`, and `GETVYRES()` from `fbcon_rotate.h`.

## Control Flow
Text drawing checks that a rotated font buffer exists, builds an `fb_image` at the transformed position, optionally applies monochrome underline/bold/reverse attributes with `ccw_update_attr()`, pads glyph data into the framebuffer pixmap scratch buffer, and calls `fb_imageblit`. Cursor drawing mirrors this flow but also updates cached cursor image, colors, size, position, hot spot, and mask before trying hardware `fb_cursor` and falling back to `soft_cursor()`. Copy, clear, and margin operations transform source/destination rectangles before invoking driver fbops. `ccw_update_start()` converts panning offsets for rotated coordinates before calling `fb_pan_display()`.

## Dependencies
The file depends on `fbcon.h`, `fbcon_rotate.h`, font rotation helpers, VT buffer reads, framebuffer drawing operations, pixmap padding helpers, memory allocation, and `soft_cursor()`.

## Integration Points
`fbcon.c` selects this backend when the active console rotation is `FB_ROTATE_CCW` and rotation support is built. `fbcon_rotate.c` prepares `par->rotated.buf`, and framebuffer drivers provide the final `fb_copyarea`, `fb_fillrect`, `fb_imageblit`, `fb_cursor`, and pan callbacks.

## Risks
All coordinate math is rotation-specific and sensitive to virtual y resolution, font width/height, and scroll mode. `ccw_putcs()` walks the character string backward, so off-by-one errors can reverse or corrupt output. Temporary attribute and cursor-mask allocations occur in drawing paths, including GFP_ATOMIC allocations for cursor updates. If `par->rotated.buf` is absent, rendering silently returns.

## Test and Build Signals
Build requires `CONFIG_FRAMEBUFFER_CONSOLE_ROTATION`. Runtime signals include readable console text at 270 degrees, correct cursor position and shape, correct underline/bold/reverse rendering on monochrome visuals, clean scrolling/panning, and no fallback failures when hardware cursor support is absent.
