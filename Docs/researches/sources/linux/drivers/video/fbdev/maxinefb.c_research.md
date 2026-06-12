# Research: sources/linux/drivers/video/fbdev/maxinefb.c

## Purpose
This file implements fixed-mode onboard framebuffer support for DECstation 5000/xx "Maxine" systems.

## Important APIs/Data Structures
It defines static `fb_info`, `maxinefb_defined`, `maxinefb_fix`, and `maxinefb_ops`. Public RAMDAC helpers `maxinefb_ims332_write_register()` and `maxinefb_ims332_read_register()` access the Inmos IMS332 palette/cursor registers. `maxinefb_setcolreg()` implements palette programming.

## Control Flow
`maxinefb_init()` rejects disabled fb options and non-Maxine MIPS machine types, clears framebuffer memory, erases cursor RAM, fills `fb_info`, allocates a 256-entry cmap, and registers the framebuffer. Exit unregisters the framebuffer.

## Dependencies
It depends on MIPS machine type data from `asm/bootinfo.h`, hardware addresses and IMS332 register definitions from `video/maxinefb.h`, and the fbdev core.

## Integration Points
It registers a classic fbdev device through `register_framebuffer()`. The fbdev cmap path calls `maxinefb_setcolreg()`, which writes IMS332 palette entries.

## Risks
The driver uses fixed physical addresses and volatile pointer accesses, so it is tightly bound to the DECstation memory map. It clears only an initial framebuffer range and has minimal error cleanup if cmap allocation succeeds but registration fails.

## Test/Build Signals
Signals include module or built-in initialization only on `MACH_DS5000_XX`, `/dev/fb*` registration with 1024x768x8 pseudocolor mode, and palette changes reflected through IMS332 writes.
