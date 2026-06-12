# Research: sources/linux/drivers/video/fbdev/matrox/matroxfb_accel.h

## Purpose
This header exposes the Matrox acceleration initialization hook to the base driver. It keeps the drawing implementation private while allowing mode-setting code to reconfigure fbdev callbacks after each mode change.

## Important APIs and Data Structures
The only public API is `void matrox_cfbX_init(struct matrox_fb_info *minfo)`. `struct matrox_fb_info` is supplied by `matroxfb_base.h`.

## Control Flow
The header has no runtime control flow. The base driver includes it and calls `matrox_cfbX_init()` during `matroxfb_set_par()` after hardware mode restore.

## Dependencies
It includes `matroxfb_base.h` for the device structure and include guard `__MATROXFB_ACCEL_H__`.

## Integration Points
`matroxfb_accel.c` implements the function, and `matroxfb_base.c` uses it to install accelerated or software fbdev operations into the per-device `fb_ops`.

## Risks
The header exposes a single broad initialization function, so all depth/chip decisions happen in the C file. Callers must ensure `minfo->fbcon.var`, `minfo->curr`, capabilities, and MMIO mappings are valid before calling it.

## Test and Build Signals
Build coverage is clean linkage between base and acceleration objects. Runtime coverage is successful callback setup after mode changes and correct drawing behavior when acceleration is enabled or disabled.
