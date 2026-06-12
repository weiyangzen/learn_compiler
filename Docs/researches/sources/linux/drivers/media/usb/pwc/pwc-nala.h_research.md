# Research: sources/linux/drivers/media/usb/pwc/pwc-nala.h

## Purpose
This include file supplies static Nala-family mode table entries for early PWC cameras.

## Important APIs/data structures
The file is included directly into `Nala_table[PSZ_MAX][PWC_FPS_MAX_NALA]` in `pwc-ctrl.c`. Each initializer matches `struct Nala_table_entry`, carrying a USB alternate setting, compressed flag, and 3-byte mode command.

## Control flow
There is no standalone control flow. `set_video_mode_Nala()` indexes the included table after clamping requested size and frame rate.

## Dependencies
It depends on the surrounding declaration in `pwc-ctrl.c` for `struct Nala_table_entry`, `PSZ_MAX`, and table dimensions. It is not compiled as an independent translation unit.

## Integration points
The table drives Nala mode setup in `pwc-ctrl.c`, including available sizes, frame rates, compression status, and camera command bytes.

## Risks
Because this is a raw initializer include, structural changes in `struct Nala_table_entry` or array dimensions require carefully updating this file. Unsupported modes are represented by zero entries, and wrong compressed flags affect frame sizing and codec1 initialization.

## Test/build signals
Build signals include successful compilation of `pwc-ctrl.c` after including this header. Runtime signals include correct mode selection on Nala devices and expected rejection of unsupported QSIF/SIF/VGA entries.
