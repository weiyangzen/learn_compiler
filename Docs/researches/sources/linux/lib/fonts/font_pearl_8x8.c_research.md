# Research: sources/linux/lib/fonts/font_pearl_8x8.c

## Purpose

This file provides the built-in `PEARL8x8` console font as static bitmap data. It is a generated font table, with comments indicating it was produced by `cpi2fnt` and combined with the alphanumeric portion of Greg Harp's old PEARL font by John Shifflett. The font covers 256 character slots and is intended to be consumed through the Linux font descriptor interface.

## Important APIs/Data Structures

- `FONTDATAMAX` is defined as `2048`, matching `256` glyphs times `8` bytes per glyph.
- `static const struct font_data fontdata_pearl8x8` contains a small header `{ 0, 0, FONTDATAMAX, 0 }` followed by the raw glyph byte array.
- Each glyph is represented by 8 bytes. Each byte is one 8-bit scanline, and the adjacent comments document the rendered bit pattern.
- `const struct font_desc font_pearl_8x8` publishes the font metadata:
  - `.idx = PEARL8x8_IDX`
  - `.name = "PEARL8x8"`
  - `.width = 8`
  - `.height = 8`
  - `.charcount = 256`
  - `.data = fontdata_pearl8x8.data`
  - `.pref = 2`

## Control Flow

There is no runtime control flow in this file. Initialization is entirely static:

1. Include `font.h` for `struct font_data`, `struct font_desc`, and the `PEARL8x8_IDX` identifier.
2. Define the raw font storage as a `static const struct font_data`.
3. Expose a global `const struct font_desc` that points consumers at `fontdata_pearl8x8.data`.

All glyph selection and rendering behavior is handled elsewhere by code that understands `struct font_desc` and the packed glyph layout.

## Dependencies

- Local dependency: `"font.h"`.
- The file relies on definitions for `struct font_data`, `struct font_desc`, and `PEARL8x8_IDX`.
- It has no dynamic allocation, external function calls, or conditional compilation.

## Integration Points

The exported integration point is `font_pearl_8x8`. Font registration or selection code can discover the font via this descriptor and use its `.data`, `.width`, `.height`, and `.charcount` fields to locate individual glyphs. Since each glyph is 8 pixels wide, one scanline maps directly to one byte, making glyph offset calculations equivalent to `character_index * 8` for consumers using this visible geometry.

The `.pref = 2` value marks the font as a preferred option relative to other compiled-in fonts, subject to the selection policy implemented outside this file.

## Risks

- The raw data size must remain consistent with `FONTDATAMAX`, `.height`, `.width`, and `.charcount`. A mismatch could cause consumers to read outside the intended glyph table or truncate visible glyphs.
- Because this is static binary-like table data, accidental byte edits are hard to review semantically and can silently corrupt individual glyphs.
- Character comments include extended characters and symbolic names, but the actual contract is the byte value order from `0x00` through `0xff`; consumers should not rely on comments for encoding behavior.
- There is no local validation that the 2048 bytes of data match the descriptor metadata.

## Test/Build Signals

- A successful C build confirms that `font.h`, `struct font_data`, `struct font_desc`, and `PEARL8x8_IDX` are available.
- Compile-time warnings would likely catch malformed initializers but not incorrect glyph art.
- Useful behavioral checks are visual console font rendering tests or table-size checks that verify `256 * 8 == FONTDATAMAX`.
- Since the file has no executable logic, runtime failures would most likely appear as garbled or misaligned glyphs when `PEARL8x8` is selected.
