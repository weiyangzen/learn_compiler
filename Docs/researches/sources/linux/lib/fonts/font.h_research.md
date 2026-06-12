# Research: sources/linux/lib/fonts/font.h

## Purpose

`font.h` provides private definitions shared by the kernel built-in font sources.

## Important APIs and Data Structures

- `FONT_EXTRA_WORDS` defines four metadata words before font bitmap data.
- `struct font_data` stores `extra[]` metadata followed by flexible `data[]` bytes and is packed.
- Font index macros such as `VGA8x8_IDX`, `FONT10x18_IDX`, and `TER10x18_IDX` assign stable IDs for built-in fonts.

## Control Flow

There is no executable control flow. The header supplies layout and constants consumed at compile time by font data files.

## Dependencies

The header includes `linux/font.h` for the public `struct font_desc` and related font interfaces.

## Integration Points

Individual `font_*.c` files define static `struct font_data` blobs and exported `struct font_desc` records using these indices. The font registry can use the indices to identify built-in fonts.

## Risks

Changing `struct font_data` layout would affect every built-in font blob. Index changes can break consumers that expect stable ordering or IDs. The packed flexible-array layout assumes font sources provide correctly sized byte data.

## Test and Build Signals

Signals include all font sources compiling with the header, expected `struct font_desc` initializers using defined indices, and binary size/layout checks for font data arrays where available.
