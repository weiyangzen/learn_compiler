# Research: sources/linux/drivers/video/fbdev/core/fbcon_rotate.h

## Purpose
`fbcon_rotate.h` declares the fbcon rotation interface and helper macros for rotated backends. It abstracts effective virtual x/y resolution under different scroll modes and hides empty backend setters when rotation is not configured.

## Important APIs and Data Structures
The key declarations are `fbcon_rotate_font()`, `fbcon_set_bitops_cw()`, `fbcon_set_bitops_ud()`, and `fbcon_set_bitops_ccw()`. `GETVYRES()` chooses `info->var.yres` for redraw/move-only scrolling and `yres_virtual` otherwise. `GETVXRES()` similarly chooses physical or virtual x resolution, also requiring `fix.xpanstep` for virtual x use.

## Control Flow
There is no independent runtime flow. Rotated bitops call `GETVXRES()` and `GETVYRES()` during every coordinate transform. `fbcon.c` calls the bitops setter declarations when selecting the backend for the active rotation. If rotation support is disabled, the setter functions compile to no-ops.

## Dependencies
The header depends on fbcon-private structures and framebuffer mode fields from `struct fb_info`, including `var`, `fix`, and scroll-mode information from `fbcon.h`.

## Integration Points
Clockwise, counter-clockwise, and upside-down rendering files include this header for coordinate helpers and declarations. `fbcon.c` includes it to choose rotation backends and call the font rotation hook exposed through `fbcon_bitops`.

## Risks
The physical-versus-virtual resolution decision is central to rotated panning correctness. If a driver reports x/y pan or virtual resolutions inconsistently, rotated blits and cursors can be placed outside the visible area. No-op setters under disabled rotation mean callers must separately force unrotated behavior, which `fbcon.c` does.

## Test and Build Signals
Build signals include successful compilation with and without `CONFIG_FRAMEBUFFER_CONSOLE_ROTATION`. Runtime signals are correct rotated drawing on redraw-only, pan, and virtual-resolution framebuffer configurations.
