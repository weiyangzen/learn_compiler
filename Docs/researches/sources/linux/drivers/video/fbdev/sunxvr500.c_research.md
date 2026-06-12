# Research: sources/linux/drivers/video/fbdev/sunxvr500.c

## Purpose
`sunxvr500.c` is the fbdev PCI driver for Sun/3DLABS XVR-500 Expert3D-family devices on sparc64. Unlike the simpler XVR drivers, it programs RAMDAC color registers and mirrors 8 bpp drawing into two framebuffer regions to compensate for uncertain window-id plane behavior.

## Important APIs/Data Structures
`struct e3d_info` stores `fb_info`, `pci_dev`, a spinlock, mapped framebuffer and RAMDAC pointers, base-register offsets, 8-bit buffer offsets and difference, OF node geometry, framebuffer size, and pseudo palette. RAMDAC constants describe video layout registers (`RAMDAC_VID_WH`, `RAMDAC_VID_CFG`, `RAMDAC_VID_8FB_0`, etc.) and CLUT access registers.

Important routines include `e3d_clut_write()`, `e3d_setcolreg()`, `e3d_imageblit()`, `e3d_fillrect()`, `e3d_copyarea()`, `e3d_get_props()`, `e3d_set_fbinfo()`, and `e3d_pci_register()`. `e3d_ops` combines default IOMEM read/write/mmap with custom color and drawing hooks.

## Control Flow
`e3d_init()` checks modesetting/fb options, then registers the PCI driver. Probe removes aperture conflicts, finds the OF node, ignores secondary output devices without `device_type`, enables PCI, allocates `fb_info`, reads PCI BAR0 to interpret RAMDAC framebuffer offsets, maps RAMDAC registers from PCI region 1, reads the two 8 bpp framebuffer offsets, requests PCI region 0, reads OF geometry, derives line length from the RAMDAC video config, maps the selected 8 bpp framebuffer window, initializes fbdev fields and color map, saves drvdata, and registers the framebuffer.

Runtime drawing locks the device, performs generic cfb drawing at `screen_base`, temporarily advances `screen_base` by `fb8_buf_diff`, repeats the operation into the second 8 bpp buffer, and restores the pointer. Palette writes update both the fbdev pseudo palette for truecolor entries and the hardware CLUT through the RAMDAC index/data registers.

## Dependencies
The file depends on PCI, aperture helpers, Open Firmware PCI nodes, fbdev cfb software drawing helpers, spinlocks, and MMIO accessors. It assumes specific Expert3D RAMDAC layout and 3DLABS/Sun PCI ids.

## Integration Points
The PCI driver is named `e3d` and matches several 3DLABS device/subsystem ids. OF properties provide display geometry, while PCI resources provide framebuffer and register windows. fbdev userspace interacts through standard read/write/mmap plus accelerated-looking custom draw hooks that internally call cfb routines twice.

## Risks
The source comments document uncertainty around the `dev-comm` OF property and dual 8 bpp framebuffer regions; the duplicate-draw workaround is deliberately conservative but can hide deeper layout issues. Probe depends on RAMDAC registers containing valid offsets and line-size encodings. Depth values outside the switch cases can leave pitch unset. There is no remove callback, and bind attributes are suppressed.

## Test/Build Signals
Build needs sparc64 PCI/OF fbdev support. Runtime validation should cover primary-output detection via `device_type`, RAMDAC mapping from region 1, framebuffer mapping from adjusted BAR0/region 0, CLUT writes, duplicate fill/copy/image paths, 8/16/24/32 bpp line-length calculations, failure unwind paths, and disablement through `fb_modesetting_disabled("e3d")` or `fb_get_options("e3d")`.
