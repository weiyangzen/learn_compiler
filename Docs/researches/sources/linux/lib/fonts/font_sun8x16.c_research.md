# Research: sources/linux/lib/fonts/font_sun8x16.c

## Purpose

`sources/linux/lib/fonts/font_sun8x16.c` provides the built-in `SUN8x16` console font as a fixed bitmap asset. It contains the 256-character glyph table for an 8-pixel-wide, 16-pixel-high font and exposes a `struct font_desc` named `font_sun_8x16` so the Linux font selection code can discover the font metadata and bitmap pointer.

The file has no runtime algorithm beyond static initialization. Its main role is to bind a packed byte array to the common font descriptor contract from `font.h`.

## Important APIs/Data Structures

- `FONTDATAMAX` is defined as `4096`, matching `256 chars * 16 rows * 1 byte per row` for an 8x16 font.
- `static const struct font_data fontdata_sun8x16` stores a small header-like initializer `{ 0, 0, FONTDATAMAX, 0 }` followed by the raw glyph bytes.
- `const struct font_desc font_sun_8x16` is the externally visible descriptor:
  - `.idx = SUN8x16_IDX`
  - `.name = "SUN8x16"`
  - `.width = 8`
  - `.height = 16`
  - `.charcount = 256`
  - `.data = fontdata_sun8x16.data`
  - `.pref = 10` on `__sparc__`, otherwise `-1`

Each glyph is represented as 16 bytes, one byte per scanline. Bit positions within each byte encode foreground pixels for an 8-pixel row.

## Control Flow

There is no executable control flow in this file. Compilation initializes `fontdata_sun8x16` and `font_sun_8x16` in read-only data. Runtime users interact indirectly by selecting or iterating font descriptors elsewhere, then reading `.data` according to `.width`, `.height`, and `.charcount`.

The only conditional behavior is compile-time:

- When `__sparc__` is defined, `font_sun_8x16.pref` is `10`, making this font preferred on SPARC.
- For other architectures, `.pref` is `-1`, leaving it as a non-preferred built-in option.

## Dependencies

- Includes `"font.h"` for `struct font_data`, `struct font_desc`, and `SUN8x16_IDX`.
- Depends on consumers honoring the font descriptor layout and interpreting `.data` as packed monochrome glyph rows.
- Has no direct dependency on Linux module APIs, dynamic allocation, I/O, locking, or generated code.

## Integration Points

`font_sun_8x16` is the integration surface. Other font registry or console rendering code can reference this descriptor to discover the font and obtain `fontdata_sun8x16.data`.

The descriptor fields must remain internally consistent:

- `FONTDATAMAX` must equal the actual byte count in `fontdata_sun8x16.data`.
- `.width`, `.height`, and `.charcount` must describe the packed bitmap table.
- `.idx` must match the index expected by the shared font registry.

The SPARC-specific `.pref` value integrates with architecture-sensitive default font selection.

## Risks

- Bitmap table corruption is easy to miss at compile time because the glyph data is a large numeric initializer with limited structural checks.
- Changing `.width`, `.height`, `.charcount`, or `FONTDATAMAX` without regenerating the bitmap table would make consumers calculate incorrect glyph offsets.
- Because glyphs are addressable by character index, missing or extra bytes can shift every later glyph while preserving valid C syntax.
- The 8x16 layout uses exactly one byte per row; converting this file to a wider font format would require different row-stride assumptions.
- The `__sparc__` preference branch affects default font selection and should not be changed casually.

## Test/Build Signals

- A successful C build verifies the initializer syntax, `font.h` compatibility, and descriptor symbol definition.
- Size consistency can be checked by confirming `FONTDATAMAX == 4096` and `4096 == 256 * 16 * 1`.
- Runtime validation would be visual: selecting `SUN8x16` in a console path should render expected 8x16 glyphs without shifted, clipped, or garbled characters.
- Architecture build coverage should include a non-SPARC build for `.pref = -1`; SPARC build coverage would verify `.pref = 10` compiles through the conditional.
