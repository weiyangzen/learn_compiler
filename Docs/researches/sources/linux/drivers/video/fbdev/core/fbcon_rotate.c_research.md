# Research: sources/linux/drivers/video/fbdev/core/fbcon_rotate.c

## Purpose
`fbcon_rotate.c` owns the rotated font cache used by rotated fbcon backends. It converts the active VC font into a rotated glyph buffer and stores it in `fbcon_par`.

## Important APIs and Data Structures
The file exports `fbcon_rotate_font(struct fb_info *info, struct vc_data *vc)`. It uses `info->fbcon_par`, `par->p->fontdata`, `par->rotate`, and `par->rotated.{fontdata,buf,bufsize,buf_rotate}`. The actual glyph transformation is delegated to `font_data_rotate()`.

## Control Flow
The function returns immediately if the cached rotated buffer already matches the current font data and rotation. Otherwise it updates cache metadata, synchronizes the framebuffer if `fb_sync` exists, calls `font_data_rotate()` with font width, height, charcount, rotation, existing buffer, and buffer-size pointer, then stores the returned buffer. On error it frees and clears the previous rotated buffer to avoid later rendering from stale memory.

## Dependencies
It depends on Linux framebuffer and font APIs, `fbcon.h`, `fbcon_rotate.h`, slab allocation via `kfree()`, and optional driver `fb_sync`.

## Integration Points
`fbcon_cw.c`, `fbcon_ccw.c`, and `fbcon_ud.c` set `.rotate_font = fbcon_rotate_font` in their `fbcon_bitops`. `fbcon.c` calls the selected backend's rotate-font hook during console setup, mode changes, and rotation changes before rendering text through rotated bitops.

## Risks
If `font_data_rotate()` fails, rotated output stops because the buffer is cleared. Cache invalidation is based on font data pointer and rotation only; callers must ensure font metadata changes also result in correct cache refresh. Synchronization before replacing buffers is important for hardware that may still read old image data.

## Test and Build Signals
Build requires rotation support and font rotation helpers. Runtime signals include successful rotation changes after font changes, no stale glyphs after switching fonts, and graceful fallback to unrotated rendering if font rotation allocation fails in fbcon setup.
