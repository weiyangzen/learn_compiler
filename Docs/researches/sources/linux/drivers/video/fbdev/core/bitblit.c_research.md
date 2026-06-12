# Research: sources/linux/drivers/video/fbdev/core/bitblit.c

## Purpose
This file provides the standard pixel-based framebuffer console blitting backend. It translates console character-cell operations into fbdev image, fill, copy, cursor, and pan operations using the active font and `fb_info->fbops`.

## Important APIs and Data Structures
The core callback table is `bit_fbcon_bitops`, installed by `fbcon_set_bitops_ur()`. Operations include `bit_bmove`, `bit_clear`, `bit_putcs`, `bit_clear_margins`, `bit_cursor`, and `bit_update_start`. It uses `struct fb_image`, `struct fb_fillrect`, `struct fb_copyarea`, `struct fb_cursor`, `struct vc_data`, and `struct fbcon_par`. `update_attr()` modifies glyph bitmaps for underline, bold, and reverse video.

## Control Flow
Console scrolls call `bit_bmove()` and become `fb_copyarea()`. Clears become `fb_fillrect()`. Character output batches glyphs into `info->pixmap`, handling aligned and unaligned font widths separately, then calls `fb_imageblit()`. Cursor updates compare cached cursor state, build only changed cursor fields, try the driver's `fb_cursor()`, and fall back to `soft_cursor()` on failure. Start updates call `fb_pan_display()`.

## Dependencies
The file depends on fbcon internals, virtual console state, font data, fbdev drawing operations, pixmap buffer allocation helpers, and optional driver hardware cursor support.

## Integration Points
`fbcon_set_bitops_ur()` is called by fbcon setup to select unrotated bitblit rendering. Driver-provided or generic `fb_ops` implementations do the actual memory/hardware operations.

## Risks
`info->pixmap.size` must be large enough for at least one glyph cell or character output can make no progress. Attribute rendering uses atomic allocations and can silently skip output on allocation failure. Cursor state caching must remain synchronized with font, position, and shape changes.

## Test and Build Signals
Build coverage requires `FRAMEBUFFER_CONSOLE=y` because the Makefile only includes this file then. Runtime signals include correct fbcon scrolling, clearing margins, rendering fonts with widths not divisible by 8, underline/bold/reverse attributes, software cursor fallback, and panning via `update_start`.
