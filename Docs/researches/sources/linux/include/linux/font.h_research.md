# Research: sources/linux/include/linux/font.h

## Purpose
This header defines kernel soft-font data contracts, glyph geometry helpers, font-data reference helpers, rotation helpers, and built-in font descriptors for console/video users.

## Important APIs/Data Structures
- `font_glyph_pitch()` rounds a glyph scanline width in bits up to bytes.
- `font_glyph_size()` multiplies pitch by vertical pitch.
- `font_data_t` represents raw monochrome glyph data with an implementation-defined hidden header containing checksum, data-byte count, and reference count.
- `font_data_buf()`, `font_data_import()`, `font_data_get()`, `font_data_put()`, `font_data_size()`, `font_data_is_equal()`, and `font_data_export()` manage font data.
- Rotation helpers transform glyphs or whole font data by 90/180/270 degree steps.
- `struct font_desc` describes a named font, dimensions, character count, data pointer, and preference score.
- `find_font()` and `get_default_font()` select fonts; built-in descriptors expose VGA, Terminus, Sun, Pearl, Mini, Acorn, and other fonts.

## Control Flow
Display code selects a font by name or resolution, computes glyph layout, obtains raw glyph bytes through `font_data_buf()`, and may rotate font data for display orientation. Imported font data uses reference counting and can be exported back into `struct console_font`.

## Dependencies
The header depends on Linux math and type helpers plus a forward declaration of `struct console_font`.

## Integration Points
It is consumed by console, framebuffer, and DRM console code that renders monochrome bitmap fonts.

## Risks
`font_data_t` is not a plain allocation despite appearing as bytes; callers must use helpers so the hidden metadata and reference count stay valid. Width is in bits, not bytes. Rotated buffers require correct size handling through `bufsize`.

## Test/Build Signals
Build signals include references to all configured built-in fonts. Runtime tests should verify pitch/size calculations, import/export round-trips, reference put return behavior, font equality, default font selection, and rotated glyph dimensions/content.
