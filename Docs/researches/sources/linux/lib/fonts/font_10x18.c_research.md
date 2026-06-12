# Research: sources/linux/lib/fonts/font_10x18.c

## Purpose

`font_10x18.c` provides the compiled-in 10x18 bitmap console font.

## Important APIs and Data Structures

- `FONTDATAMAX` is `9216`, matching 256 glyphs times 18 rows times 2 bytes per row.
- `fontdata_10x18` is a static `struct font_data` with metadata and raw glyph bytes.
- `font_10x18` is the exported `struct font_desc` describing index, name, width, height, character count, data pointer, and preference.

## Control Flow

The file contains no runtime logic. It statically initializes the bitmap data for character codes 0 through 255, then defines a descriptor with width `10`, height `18`, and `charcount` `256`. On SPARC the preference is `5`; otherwise it is `-1`.

## Dependencies

The source depends on the private `font.h` layout, public font descriptor definitions, and architecture conditional `__sparc__`.

## Integration Points

When `CONFIG_FONT_10x18` is enabled, the fonts Makefile builds this object into the font library. Console or display code can select the `font_10x18` descriptor and render glyphs from `fontdata_10x18.data`.

## Risks

The glyph blob must remain consistent with the declared dimensions and character count. A mismatch between `FONTDATAMAX`, actual data length, width, height, or row byte stride would corrupt rendering. Because this is static data, errors are visual rather than algorithmic.

## Test and Build Signals

Signals include successful build with `CONFIG_FONT_10x18`, descriptor dimensions matching the data size, font registry discovery of name `10x18`, and visual console rendering checks for ASCII, control, and high-half glyphs.
