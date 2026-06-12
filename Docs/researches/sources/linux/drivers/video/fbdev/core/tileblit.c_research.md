# Research: sources/linux/drivers/video/fbdev/core/tileblit.c

## Purpose
This file adapts framebuffer console operations to hardware or driver tile operations. Instead of drawing font bitmaps directly, fbcon requests tile copies, fills, blits, cursor updates, and panning through `info->tileops`.

## Important APIs/Data Structures
The central API is `fbcon_set_tileops(struct vc_data *vc, struct fb_info *info)`, which installs `tile_fbcon_bitops` into `struct fbcon_par`. The file builds `struct fb_tilearea`, `struct fb_tilerect`, `struct fb_tileblit`, `struct fb_tilecursor`, and `struct fb_tilemap` requests and passes them to `struct fb_tile_ops`.

## Control Flow
Fbcon calls the bitops callbacks for screen movement, clearing, character output, margin clearing, cursor changes, and display-start updates. `tile_putcs()` copies character indices into the fbdev pixmap scratch buffer before calling `fb_tileblit()`. `tile_update_start()` pans the display through `fb_pan_display()` and mirrors the updated offsets back into fbcon state. `fbcon_set_tileops()` also uploads the active font as a tilemap when font data is available.

## Dependencies
The file depends on fbdev console internals, `struct vc_data`, the console cursor constants, and driver-provided `info->tileops`. It also uses `fb_get_buffer_offset()` to allocate temporary pixmap storage for tile indices.

## Integration Points
Drivers that expose tile acceleration plug into fbcon by providing `info->tileops` and letting fbcon call `fbcon_set_tileops()`. The code bridges console cell coordinates and font metadata to the lower-level tile API.

## Risks
The implementation assumes `info->tileops` callbacks are present and correctly handle tile units rather than pixels. Margin calculations divide by font width and height, so invalid font metrics would break clipping. `tile_putcs()` relies on pixmap scratch space large enough for the requested glyph indices.

## Test/Build Signals
Build coverage requires framebuffer console support and the tile operation definitions in fbdev headers. Runtime signals include correct text scrolling, clearing, cursor shape changes, and margin clearing on a tile-accelerated framebuffer.
