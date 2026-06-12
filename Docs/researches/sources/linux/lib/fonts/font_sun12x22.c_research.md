# Research: sources/linux/lib/fonts/font_sun12x22.c

## Purpose

This file provides the built-in `SUN12x22` console font as static bitmap data. It defines a 12-pixel-wide, 22-scanline-tall font with 256 glyphs. The table is larger than byte-aligned 8-pixel fonts because each 12-bit scanline is stored in two bytes.

## Important APIs/Data Structures

- `FONTDATAMAX` is defined as `11264`, matching `256` glyphs times `44` bytes per glyph.
- `static const struct font_data fontdata_sun12x22` contains a header `{ 0, 0, FONTDATAMAX, 0 }` followed by raw glyph data.
- Each glyph has 22 scanlines, and each scanline uses 2 bytes to hold 12 visible bits plus padding.
- `const struct font_desc font_sun_12x22` publishes the font metadata:
  - `.idx = SUN12x22_IDX`
  - `.name = "SUN12x22"`
  - `.width = 12`
  - `.height = 22`
  - `.charcount = 256`
  - `.data = fontdata_sun12x22.data`
  - `.pref = 5` on `__sparc__`
  - `.pref = -1` otherwise

## Control Flow

There is no runtime control flow in this file. The file statically initializes the font data and then publishes a descriptor for external font selection and rendering code.

The only conditional behavior is compile-time selection of the descriptor preference:

1. If `__sparc__` is defined, `.pref` is set to `5`.
2. On other architectures, `.pref` is set to `-1`.

All glyph lookup, interpretation of padded scanlines, and display rendering are performed by external consumers.

## Dependencies

- Local dependency: `"font.h"`.
- The file requires `struct font_data`, `struct font_desc`, and `SUN12x22_IDX`.
- The only conditional compilation dependency is the architecture macro `__sparc__`.
- There are no external function calls, dynamic allocations, or included kernel headers beyond the local font interface.

## Integration Points

The exported integration point is `font_sun_12x22`. Consumers use the descriptor fields to identify the font, determine glyph geometry, and access the packed glyph data.

For glyph indexing, each character cell occupies `22 * 2 = 44` bytes because the 12-pixel width rounds up to a 16-bit storage pitch. External font rendering and transformation code must use the descriptor dimensions and shared font helpers rather than assuming one byte per row.

The architecture-specific `.pref` value makes this font preferred on SPARC systems and generally non-preferred elsewhere.

## Risks

- The 12-bit visible width depends on correct handling of padded bits in the second byte of each scanline. Consumers that assume all 16 stored bits are visible could render unwanted padding.
- The table size must stay consistent with `FONTDATAMAX`, `.width`, `.height`, and `.charcount`; the expected data length is `256 * 22 * 2`.
- Manual edits to glyph bytes are difficult to validate by inspection and could corrupt individual glyphs without causing compile failures.
- The architecture-specific preference means behavior can differ across builds even though the glyph data is identical.

## Test/Build Signals

- A successful build verifies availability of the shared font declarations and the `SUN12x22_IDX` constant.
- Compile-time checks can catch malformed initializers, but they do not prove glyph table completeness or visual correctness.
- Useful validation includes confirming `FONTDATAMAX == 256 * 22 * 2` and rendering selected glyphs to ensure 12-bit rows are interpreted with the expected padding.
- SPARC and non-SPARC builds should be checked if font preference behavior matters, because `.pref` intentionally differs by architecture.
