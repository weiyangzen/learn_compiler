# Research: sources/linux/lib/fonts/font_7x14.c

## Purpose

`font_7x14.c` defines the built-in Linux console font named `7x14`. The header comment says it was adapted from `font_8x16.c` by Jurriaan Kalkman in 05-2005. It provides 256 glyphs, each represented by 14 row bytes, and exposes them through a 7-pixel-wide, 14-pixel-high font descriptor.

The file is a static font asset in C form. Its purpose is to make the `7x14` bitmap data available to the kernel font subsystem without runtime generation.

## Important APIs and Data Structures

- `FONTDATAMAX` is defined as `3584`, matching `256 * 14`.
- `static const struct font_data fontdata_7x14` stores `{ 0, 0, FONTDATAMAX, 0 }` followed by the glyph bytes.
- `const struct font_desc font_7x14` is the exported descriptor:
  - `.idx = FONT7x14_IDX`
  - `.name = "7x14"`
  - `.width = 7`
  - `.height = 14`
  - `.charcount = 256`
  - `.data = fontdata_7x14.data`
  - `.pref = 0`
- The glyph rows are byte values with comments that show the intended 7-bit bitmap. The storage still uses whole bytes even though the descriptor width is 7.

## Control Flow

The file has no executable control flow. Initialization is static:

1. The compiler creates the private `fontdata_7x14` table.
2. The compiler exports `font_7x14` as a `const struct font_desc`.
3. External code selects the descriptor and reads glyph rows using a 14-byte stride per character.

All rendering decisions, clipping, bit extraction, and fallback selection happen outside this source file.

## Dependencies

- Includes local `font.h`.
- Uses `struct font_data` from `font.h`.
- Uses `FONT7x14_IDX` from `font.h`.
- Uses `struct font_desc` provided through `<linux/font.h>`.
- Does not include any rendering code, kernel subsystem calls, or generated helper functions.

## Integration Points

The public symbol `font_7x14` integrates this table into the built-in font set. The descriptor index must align with `FONT7x14_IDX`, and the descriptor dimensions must align with the glyph table's physical layout.

External renderers should use `font_7x14.data` and a 14-row stride. The static `fontdata_7x14` object is not visible outside this translation unit, which keeps the raw storage details local while exposing a stable descriptor.

## Risks

- `FONTDATAMAX`, `.height`, and `.charcount` must remain consistent at 3,584 bytes total. Any inconsistency risks out-of-bounds reads or corrupted glyph indexing.
- This font uses 7 active pixels per row in byte storage, so incorrect bit alignment can produce subtle visual shifts.
- The source is over 4,000 lines of data, making manual review of edits difficult.
- Some glyph comments include displayed extended characters. Encoding or editor changes could alter comments without changing bytes, or confuse review of high-code glyphs.
- `.pref = 0` means it participates as a normal candidate in font selection; changing preference changes integration behavior even when bitmap data is unchanged.

## Test and Build Signals

- Build success verifies the descriptor and index names are available and type-compatible.
- Static consistency checks should confirm `FONTDATAMAX == 256 * 14`, `.height == 14`, `.width == 7`, and `.charcount == 256`.
- Runtime testing should select the `7x14` font and inspect glyph alignment, row height, and extended-code rendering.
- Visual regression testing is the main behavioral signal because the file contains static bitmap assets rather than algorithmic logic.
