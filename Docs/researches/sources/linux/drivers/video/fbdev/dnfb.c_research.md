# Research: sources/linux/drivers/video/fbdev/dnfb.c

## Purpose
This file implements the Apollo monochrome framebuffer driver for DN/Apollo hardware. It exposes a fixed 1280x1024 1bpp packed-pixel framebuffer and uses Apollo-specific blitter control registers for copy operations.

## Important APIs/Data Structures
The driver defines Apollo register addresses, ROP constants, `dnfb_var`, `dnfb_fix`, and `dn_fb_ops`. The main callbacks are `dnfb_blank()` and `dnfb_copyarea()`. Probe allocates a `struct fb_info`, assigns fixed mode metadata, allocates a 2-entry colormap, and registers fbdev.

## Control Flow
`dnfb_init()` exits unless the machine is Apollo and fb options allow loading. It registers a platform driver and a matching platform device. Probe initializes the framebuffer info, registers it, then programs Apollo control registers for normal blit mode, source-plane data, and copy ROP. `dnfb_copyarea()` computes copy direction, word masks, alignment shifts, and y deltas before issuing hardware-assisted memory writes row by row.

## Dependencies
The driver depends on Apollo/Amiga architecture headers, `MACH_IS_APOLLO`, ISA-to-memory address translation through `isaIO2mem`, fbdev core helpers, platform devices, and cfb fill/image helpers for non-copy drawing.

## Integration Points
The driver self-creates the `dnfb` platform device on Apollo systems and registers a classic fbdev node. Fbcon uses the fixed monochrome mode and the custom copyarea operation for scrolling.

## Risks
The driver uses hard-coded physical and I/O addresses and assumes Apollo hardware semantics. `screen_base` is assigned from `smem_start` without an ioremap path in this file, so it depends on architecture mappings. The custom copy routine has intricate mask and alignment handling that is sensitive to off-by-one errors.

## Test/Build Signals
Build coverage requires Apollo-specific architecture support. Runtime signals include successful module init only on Apollo, the "apollo frame buffer alive and kicking" log, visible blank/unblank behavior, and correct console scrolling without corrupted monochrome rows.
