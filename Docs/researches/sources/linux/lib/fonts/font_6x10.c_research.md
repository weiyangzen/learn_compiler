# Research: sources/linux/lib/fonts/font_6x10.c

## Purpose

`font_6x10.c` provides the built-in Linux console font named `6x10`. It is a static bitmap font table for 256 character codes, where each glyph is represented as 10 one-byte scanlines and the descriptor advertises a 6-pixel width and 10-pixel height.

The file has no executable rendering logic. Its role is to compile font bytes into the kernel font library so other console/font code can select `font_6x10` and interpret the byte stream according to the descriptor metadata.

## Important APIs and Data Structures

- `FONTDATAMAX` is defined as `2560`, matching `256` glyphs multiplied by `10` rows per glyph.
- `static const struct font_data fontdata_6x10` stores a four-word metadata prefix initialized to `{ 0, 0, FONTDATAMAX, 0 }`, followed by the packed glyph byte array.
- `const struct font_desc font_6x10` is the exported descriptor:
  - `.idx = FONT6x10_IDX`
  - `.name = "6x10"`
  - `.width = 6`
  - `.height = 10`
  - `.charcount = 256`
  - `.data = fontdata_6x10.data`
  - `.pref = 0`
- The byte comments show the intended bitmap row shape. Because rows are stored in bytes even for 6-pixel glyphs, the active columns occupy the high bits of each byte while unused low bits remain part of the storage format.

## Control Flow

There is no runtime control flow in this file. Compile-time initialization creates `fontdata_6x10` and `font_6x10`. Runtime users consume `font_6x10.data` by calculating a glyph offset as character index multiplied by the descriptor height, then reading 10 bytes for the character's rows.

The relevant flow is data-driven:

1. Font selection code sees the `font_desc` with index `FONT6x10_IDX` and name `6x10`.
2. Rendering code uses `.width`, `.height`, and `.charcount` to validate layout and character coverage.
3. Rendering code reads `.data` as contiguous glyph rows.

## Dependencies

- Includes local `font.h`.
- Depends on `struct font_data`, `FONT6x10_IDX`, and indirectly `struct font_desc` through `font.h` and `<linux/font.h>`.
- Does not call functions, allocate memory, include platform-specific headers, or depend on other font source files at C level.

## Integration Points

`font_6x10` integrates with the built-in font registry through the public `const struct font_desc` symbol. The descriptor index must stay aligned with `FONT6x10_IDX` in `font.h`, and the dimensions must stay aligned with how console rendering code interprets the byte array.

The static `fontdata_6x10` object is intentionally private; external users should consume only `font_6x10`. The `.data` field exposes the flexible-array payload, not the `extra` metadata prefix.

## Risks

- `FONTDATAMAX`, `.height`, and `.charcount` must remain consistent. A mismatch can cause glyph offset errors or out-of-bounds reads by consumers.
- The 6-pixel visual width is encoded in 8-bit row values. Incorrect bit alignment would render shifted or clipped glyphs even if the array length remains valid.
- Manual changes to individual bytes are hard to review because behavior is visual and spread across 2,560 bytes.
- `.pref = 0` makes this a normal candidate; changing preference can affect automatic font choice in configurations where multiple built-in fonts are available.

## Test and Build Signals

- A compile check should verify that `font_6x10.c` builds with `font.h` and `<linux/font.h>` available.
- Static consistency checks are useful: `FONTDATAMAX == 256 * 10`, `.height == 10`, `.width == 6`, and `.charcount == 256`.
- Runtime confidence comes from booting or exercising console/font selection with the `6x10` font and checking that all glyphs render with the expected spacing and row height.
- Because the file contains only static data and a descriptor, failures are most likely build/link errors from symbol or type mismatches, or visual regressions from incorrect bitmap bytes.
