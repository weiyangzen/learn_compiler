# Research: sources/linux/drivers/video/fbdev/core/fbcon_ud.c

## Purpose
`fbcon_ud.c` implements fbcon software rendering for 180-degree upside-down display rotation. It installs a `fbcon_bitops` backend that reverses both axes while preserving normal console semantics.

## Important APIs and Data Structures
The public hook is `fbcon_set_bitops_ud(struct fbcon_par *par)`. Internal operations include `ud_bmove()`, `ud_clear()`, `ud_putcs()`, `ud_putcs_aligned()`, `ud_putcs_unaligned()`, `ud_clear_margins()`, `ud_cursor()`, and `ud_update_start()`. It relies on `par->rotated.buf`, `struct fb_image`, `struct fb_cursor`, and both `GETVXRES()` and `GETVYRES()`.

## Control Flow
Block moves and fills compute destinations by subtracting source cell extents from virtual x/y resolution. Text output starts from the end of a character run, because visual order reverses under 180-degree rotation. Aligned and unaligned glyph paths handle font widths divisible or not divisible by eight bits. Cursor drawing computes reversed x/y positions, rotates cursor masks with `font_glyph_rotate_180()`, tries hardware cursor, and falls back to `soft_cursor()`. `ud_update_start()` reverses pan offsets against virtual extents before calling `fb_pan_display()`.

## Dependencies
The file depends on fbcon-private structures, VT buffer access, framebuffer image/fill/copy/cursor operations, pixmap padding helpers, font rotation helpers, and dynamic memory allocation.

## Integration Points
`fbcon.c` selects this backend for `FB_ROTATE_UD`. `fbcon_rotate.c` prepares the glyph cache. Driver fbops execute the transformed blits, fills, copies, cursor updates, and pan operations.

## Risks
Unaligned glyph drawing is more complex than the 90-degree paths because bit shifts carry across destination bytes. Incorrect `shift_low`/`shift_high` handling can corrupt adjacent glyphs. Reversed panning must account for wraparound when y offset goes negative. As with other rotation backends, missing rotated font data causes silent no-op rendering.

## Test and Build Signals
Build requires rotation-enabled fbcon. Runtime tests should include 180-degree text output with odd font widths, cursor shape changes, scrolling/panning, monochrome underline/bold/reverse attributes, and blank/margin clearing.
