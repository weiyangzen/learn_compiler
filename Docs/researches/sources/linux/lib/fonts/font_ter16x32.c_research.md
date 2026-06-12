# Research: sources/linux/lib/fonts/font_ter16x32.c

## Purpose

This file provides the built-in Terminus 16x32 console bitmap font. It is almost entirely static glyph data plus one exported `struct font_desc` named `font_ter_16x32`, allowing the generic console font registry to expose this face when `CONFIG_FONT_TER16x32` includes it.

## Important APIs/Data Structures

- `FONTDATAMAX` is `16384`, matching 256 glyphs * 32 rows * 2 bytes per 16-pixel-wide row.
- `static const struct font_data fontdata_ter16x32` stores the internal font metadata words followed by the raw glyph byte array.
- `const struct font_desc font_ter_16x32` identifies the font with `TER16x32_IDX`, name `"TER16x32"`, width `16`, height `32`, `charcount` `256`, and `.data = fontdata_ter16x32.data`.
- The descriptor sets `.pref = 5` on `__sparc__` and `.pref = -1` elsewhere, influencing default-font scoring in the generic font selector.

## Control Flow

There is no runtime control flow beyond static initialization. The file is linked into the font subsystem, and consumers reach the glyph data through the `font_ter_16x32` descriptor. The bitmap data is indexed by glyph number, with comments marking character indices throughout the table.

## Dependencies

- Includes `<linux/module.h>` and local `"font.h"`.
- Depends on the font subsystem definitions for `struct font_data`, `struct font_desc`, and `TER16x32_IDX`.
- Depends on architecture macro `__sparc__` only for the preference score.

## Integration Points

- `fonts.c` conditionally registers `&font_ter_16x32` in its `fonts[]` array when `CONFIG_FONT_TER16x32` is enabled.
- Console drivers and framebuffer console code can obtain this descriptor through `find_font("TER16x32")` or through default-font selection.
- The `font_data_t` helpers in `fonts.c` treat this as internal read-only font data because the embedded extra metadata has a zero reference count.

## Risks

- The data size and descriptor geometry must stay consistent. A mismatch between `FONTDATAMAX`, width, height, char count, and the byte array would lead to incorrect glyph reads.
- The file relies on `font_data_t` metadata being laid out immediately before `data[0]`; changing `struct font_data` layout would affect all built-in fonts.
- Because the glyph table is static and large, accidental edits are hard to review visually and may produce subtle console rendering defects.

## Test/Build Signals

- Build coverage is via successful compilation when the Terminus 16x32 font configuration is selected.
- Runtime signal is successful lookup through the font registry and correct console rendering at 16x32 geometry.
- There is no in-file self-test; validation is mostly structural: descriptor fields, glyph table size, and integration through `fonts.c`.
