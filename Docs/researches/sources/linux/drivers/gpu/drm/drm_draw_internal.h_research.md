# Research: sources/linux/drivers/gpu/drm/drm_draw_internal.h

## Purpose
`drm_draw_internal.h` is the private interface for DRM drawing helpers. It exposes bitmap addressing helpers plus prototypes for color conversion, blit, and fill routines implemented in `drm_draw.c`.

## Important APIs/Data Structures
- `drm_draw_is_pixel_fg(sbuf8, spitch, x, y)` tests one bit in a 1-bpp bitmap using most-significant-bit-first byte layout.
- `drm_draw_get_char_bitmap(font, c, font_pitch)` returns the start of a character glyph in a `struct font_desc`.
- Function declarations mirror the exported draw helpers for XRGB8888 conversion and 16/24/32-bit blit/fill operations.
- `struct iosys_map` is forward-declared to keep this private header light.

## Control Flow
The inline bit test computes `(y * spitch) + x / 8` and masks with `0x80 >> (x % 8)`. The glyph helper computes a linear offset from character code, font height, and glyph pitch. The remaining content is declarative prototypes.

## Dependencies
The header includes `linux/font.h` and `linux/types.h`. It is consumed by `drm_draw.c` and any internal DRM code that wants these drawing helpers without exposing them as UAPI.

## Integration Points
The inline helpers define the expected source bitmap representation for the blit functions. Callers that pass font glyphs or custom bitmaps must match this 1-bpp, MSB-first layout.

## Risks
The inline helpers perform no bounds checks and treat `char c` as an index into `font->data`; callers must ensure valid glyph ranges and pitches. Incorrect `spitch` or coordinates can read past source memory.

## Test/Build Signals
Compilation verifies the private prototypes and `struct font_desc` dependency. Unit-level coverage should validate bit addressing across byte boundaries and glyph offsets for multiple font heights and pitches.
