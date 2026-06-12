# Research: sources/linux/drivers/video/fbdev/mb862xx/mb862xxfb_accel.h

## Purpose

`mb862xxfb_accel.h` defines the geometry engine register offsets, command codes, type codes, color-register selectors, and raster-operation values used by MB862xx accelerated drawing.

## Important APIs/Data Structures

The header is macro-only. Major definitions include `GDC_GEO_REG_INPUT_FIFO`, draw engine special/configuration/constant registers, blit and bitmap command codes, type code encodings such as `GDC_TYPE_DRAWRECTP`, and ROP constants such as `GDC_ROP_COPY` and `GDC_ROP_XOR`.

## Control Flow

There is no control flow. `mb862xxfb_accel.c` composes these constants into FIFO words that the hardware interprets as drawing commands.

## Dependencies

The header has no external include dependency. It assumes consumers know the MB862xx command FIFO format and register layout.

## Integration Points

It is included only by the acceleration implementation in this subset. Its constants are paired with `mb862xx_reg.h` display/draw base addresses and the `outreg()` FIFO write path.

## Risks

The command surface is broad, but the driver uses only a subset. Typos in command constants, such as historical spellings in comments, would directly affect rendering. The header includes newer MB86293-or-later codes even though runtime code must still avoid unsupported commands on older chips.

## Test/Build Signals

Build signals are successful inclusion by `mb862xxfb_accel.c`. Runtime signals are correct hardware fill, copy, and bitmap operations with copy and XOR raster operations.
