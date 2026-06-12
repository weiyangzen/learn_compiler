# Research: sources/linux/lib/fonts/font_8x8.c

## Purpose

`font_8x8.c` supplies the built-in `VGA8x8` bitmap font. It is generated font data with 256 characters, 8 bytes per character, and one byte per glyph row. The total bitmap payload is 2048 bytes.

This file provides a compact fixed-width VGA-style font for renderers that need 8-by-8 character cells. The source is data-heavy, but each row includes a binary comment that documents the intended 8-pixel pattern.

## Important APIs/Data Structures

- `FONTDATAMAX` is `2048`, matching `256 * 8` rows.
- `static const struct font_data fontdata_8x8` stores the raw bitmap bytes.
- `const struct font_desc font_vga_8x8` is the descriptor consumed by the rest of the font system:
  - `.idx = VGA8x8_IDX`
  - `.name = "VGA8x8"`
  - `.width = 8`
  - `.height = 8`
  - `.charcount = 256`
  - `.data = fontdata_8x8.data`
  - `.pref = 0`

## Control Flow

There is no runtime branching or function logic. The compiler emits a static data table and one descriptor.

The effective lookup rule is `glyph_offset = character_code * 8`. From that offset, the next 8 bytes represent the glyph rows from top to bottom. A renderer can use the descriptor height as the stride and the byte bits as horizontal pixels.

## Dependencies

- Includes `"font.h"` for the font data and descriptor types and the `VGA8x8_IDX` identifier.
- Relies on consumers interpreting one byte as one 8-pixel row.
- Unlike `font_8x16.c` in this subset, this file does not include `<linux/module.h>` and does not call `EXPORT_SYMBOL`.

## Integration Points

The sole integration point is `font_vga_8x8`. It exposes the data address and metadata needed by a font selector or renderer. The `.idx` value gives the font a stable internal identity, while `.name` provides a human-readable selector string.

The `.pref = 0` field indicates that this descriptor does not declare an architecture-specific preference from this file alone; it is available as a normal built-in font candidate.

## Risks

- The table has no internal length check in the source itself; consistency depends on `FONTDATAMAX`, `.height`, `.charcount`, and the initializer byte count staying aligned.
- Generated bitmap comments are useful for review, but they can become misleading if bytes are edited without regenerating comments.
- A one-byte insertion or deletion shifts all later glyphs because the table is a flat sequence.
- Renderers must use 8 rows per glyph. Treating this data as a taller font would read into following characters.

## Test/Build Signals

- Size invariant: `FONTDATAMAX == 2048 == 256 * 8`.
- Descriptor invariant: `.width == 8`, `.height == 8`, and `.charcount == 256` match the table layout.
- A compile build should catch missing `font.h` definitions or an undefined `VGA8x8_IDX`.
- A rendering smoke test should draw ASCII letters, digits, control-symbol glyphs, and high-codepoint glyphs to detect row stride errors or bit mirroring.
