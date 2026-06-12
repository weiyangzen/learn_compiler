# Research: sources/linux/drivers/video/fbdev/core/fbcon_cw.c

## Purpose
`fbcon_cw.c` implements fbcon software rendering operations for 90-degree clockwise display rotation. It translates VC text cells into rotated framebuffer rectangles and installs a clockwise `fbcon_bitops` table.

## Important APIs and Data Structures
The public entry point is `fbcon_set_bitops_cw(struct fbcon_par *par)`. The backend supplies `cw_bmove()`, `cw_clear()`, `cw_putcs()`, `cw_clear_margins()`, `cw_cursor()`, and `cw_update_start()`. It uses rotated font data in `par->rotated.buf`, `struct fb_image` for glyph runs, `struct fb_cursor` for cursor drawing, and `GETVXRES()` for x-axis virtual extent.

## Control Flow
The backend transforms row/column coordinates by placing text along the framebuffer y axis while computing x positions from the right side of the virtual framebuffer. Glyph runs are copied from the rotated font cache into the pixmap scratch buffer, optionally rewritten for monochrome attributes, then submitted via `fb_imageblit`. Cursor updates cache image/color/size/position/mask state, generate a rotated cursor mask with `font_glyph_rotate_90()`, and use hardware cursor if available before falling back to `soft_cursor()`. Panning is converted in `cw_update_start()` by swapping offsets and adjusting x offset against virtual x resolution.

## Dependencies
The file depends on fbcon-private state, Linux font helpers, framebuffer drawing operations, pixmap buffer helpers from fbmem, VT screen reads, slab allocation, and optional hardware cursor support.

## Integration Points
`fbcon.c` selects this backend through `fbcon_set_bitops()` when console rotation is clockwise. `fbcon_rotate_font()` provides the glyph cache shared by drawing and cursor paths. Driver `fb_ops` implementations perform actual framebuffer memory operations.

## Risks
Coordinate conversion depends on `GETVXRES()` and can be wrong if virtual x resolution, xpanstep, or scroll mode assumptions differ. The drawing path chunks output based on `info->pixmap.size / cellsize`; invalid pixmap setup can cause zero or tiny chunk sizes. Cursor mask and attribute buffers are allocated in hot paths and must be freed or replaced carefully. Rendering returns early with no visible diagnostic when rotated fonts are unavailable.

## Test and Build Signals
Build requires rotation-enabled fbcon. Runtime checks should cover 90-degree output, scrolling, cursor blink and cursor shape changes, monochrome attributes, and panning on framebuffers with and without virtual x panning.
