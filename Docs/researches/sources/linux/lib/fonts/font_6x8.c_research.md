# Research: sources/linux/lib/fonts/font_6x8.c

## Purpose

`font_6x8.c` defines the built-in `6x8` bitmap font. It provides 256 glyphs, each encoded as 8 bytes, with the descriptor reporting a 6-pixel visual width and an 8-pixel height.

This file exists to make a compact console font available to the Linux font subsystem. It contains static data and one exported descriptor; it does not implement rendering, selection, validation, or conversion logic.

## Important APIs and Data Structures

- `FONTDATAMAX` is defined as `2048`, which is `256 * 8`.
- `static const struct font_data fontdata_6x8` contains the packed glyph bytes after the four-word `extra` header.
- `const struct font_desc font_6x8` is the exported descriptor:
  - `.idx = FONT6x8_IDX`
  - `.name = "6x8"`
  - `.width = 6`
  - `.height = 8`
  - `.charcount = 256`
  - `.data = fontdata_6x8.data`
  - `.pref = 0`
- Each glyph block is documented with a character index, hex code, and row comments showing the intended 6-bit bitmap shape.

## Control Flow

There is no direct control flow in `font_6x8.c`. The compiler emits static read-only data for `fontdata_6x8` and a public descriptor for `font_6x8`.

The external data access pattern is:

1. A caller obtains `font_6x8`.
2. The caller validates or uses `.width`, `.height`, and `.charcount`.
3. For character `n`, the glyph data starts at `font_6x8.data + n * 8`.
4. The caller reads 8 row bytes and masks or shifts according to the 6-pixel width expected by the renderer.

## Dependencies

- Includes local `font.h`.
- Uses `struct font_data` and `FONT6x8_IDX` from `font.h`.
- Uses `struct font_desc` through the `<linux/font.h>` include in `font.h`.
- Has no dependency on runtime services, memory allocation, locking, or other C modules.

## Integration Points

The exported `font_6x8` descriptor is the only cross-file symbol defined here. It is intended for built-in font registration/selection code that aggregates descriptors by index and name.

The descriptor's `.data` pointer references `fontdata_6x8.data`, so external renderers operate on the flexible-array payload. The private `fontdata_6x8.extra` metadata carries `FONTDATAMAX`, but normal consumers rely on the public descriptor fields for dimensions and character count.

## Risks

- Since glyphs are only 6 pixels wide but stored in bytes, bit placement matters. A valid byte can still be semantically wrong if its active bits are shifted.
- The table length, `.height`, and `.charcount` form an implicit contract. If any of them changes independently, glyph indexing will break.
- The file's value is mostly visual. Compiler success cannot catch malformed characters, swapped rows, or inconsistent stylistic edits.
- `.pref = 0` makes this a normal font-selection candidate; preference changes could unexpectedly affect default console appearance.

## Test and Build Signals

- Build success confirms that `font_6x8` matches the expected `struct font_desc` definition and that `FONT6x8_IDX` is available.
- A simple static signal is the size relationship: 2,048 data bytes for 256 glyphs at 8 rows per glyph.
- Runtime or emulator testing should force-select `6x8` and inspect representative control glyphs, ASCII glyphs, and high extended codes.
- Regression checks should include row stride behavior, because using the wrong stride would corrupt every glyph lookup after character zero.
