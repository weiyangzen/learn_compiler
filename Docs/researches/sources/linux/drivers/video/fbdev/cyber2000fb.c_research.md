# Research: sources/linux/drivers/video/fbdev/cyber2000fb.c

## Purpose
This file implements the Integraphics CyberPro 2000, 2010, and 5000 PCI framebuffer driver. It programs VGA-style registers, pixel clocks, RAMDAC power state, hardware acceleration, optional DDC/I2C buses, and fbdev registration.

## Important APIs/Data Structures
`struct cfb_info` embeds `struct fb_info` and stores MMIO pointers, chip id, PLL divisors, palette cache, RAMDAC state, MCLK values, pseudo palette, and optional bit-banged I2C adapters. `struct par_info` is the decoded hardware mode. Important fb_ops are `cyber2000fb_check_var()`, `cyber2000fb_set_par()`, `cyber2000fb_setcolreg()`, `cyber2000fb_blank()`, `cyber2000fb_pan_display()`, `cyber2000fb_fillrect()`, `cyber2000fb_copyarea()`, and `cyber2000fb_sync()`.

## Control Flow
Module init parses `cyber2000fb` options and registers a PCI driver. Probe removes conflicting apertures, enables the PCI device, requests BARs, maps the framebuffer/MMIO BAR, wakes the chip into linear MMIO mode, captures MCLK registers, and calls the common probe. The common probe initializes CyberPro registers, derives VRAM size from memory-control registers, sets a default mode, optionally registers DDC/I2C buses, and registers the framebuffer. Mode setting validates bpp, memory size, PLL divisors, and CRTC fields, then programs sequencing, CRTC, graphics, PLL, RAMDAC, fetch, pitch, and accelerator registers. Remove unregisters fbdev resources, I2C, mappings, regions, and the allocated info.

## Dependencies
The driver depends on PCI, aperture conflict removal, fbdev core helpers, I/O memory accessors, VGA-style indexed registers, optional `CONFIG_FB_CYBER2000_DDC`, optional `CONFIG_FB_CYBER2000_I2C`, and architecture-specific wake-up paths for ARM/SPARC/x86-style I/O.

## Integration Points
The driver is bound through PCI IDs for CyberPro 2000/2010/5000 chips. It exposes fbdev operations to fbcon and userspace, exports access to the first `cfb_info` for external CyberPro modules through the opaque structures declared in the header, and can create DDC/I2C adapters for monitor or companion-device access.

## Risks
The mode-setting path contains `BUG_ON()` checks if fbdev core sets an unchecked unsupported mode, so incorrect validation can become fatal. Accelerator commands require polling and can time out. Register access to bank 0 is shared with DDC/I2C and protected by a spinlock, but external modules writing registers from interrupt context are explicitly warned against in the header. Multi-card support is limited by the single `int_cfb_info` static pointer for external users.

## Test/Build Signals
Build signals include successful compilation with PCI and the selected DDC/I2C options. Runtime signals are PCI probe success, a logged VRAM/mode line, working fbcon rendering, successful panning, blank/unblank RAMDAC state changes, and no accelerator sync timeout messages during fill/copy-heavy console use.
