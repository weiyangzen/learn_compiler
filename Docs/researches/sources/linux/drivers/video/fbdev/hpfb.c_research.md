# Research: sources/linux/drivers/video/fbdev/hpfb.c

## Purpose
This file implements fbdev support for HP300 Topcat and Catseye framebuffers on internal and DIO/DIO-II buses. It discovers framebuffer geometry from hardware registers, sets up colormap and blitter access, and registers a pseudocolor fbdev device.

## Important APIs/data structures
- A single static `struct fb_info fb_info` stores the driver instance.
- Global `fb_regs` and `fb_bitmask` hold the mapped control-register base and active plane mask.
- `hpfb_defined` is populated from hardware width, height, visible dimensions, and plane count.
- `hpfb_setcolreg()`, `hpfb_blank()`, `hpfb_copyarea()`, `hpfb_fillrect()`, and `hpfb_sync()` implement fbdev operations.
- `topcat_blit()` programs the block mover for copy/fill/clear operations.
- `hpfb_init_one()` initializes either internal or DIO-discovered devices.

## Control flow
Module init checks HP300 and fb options, registers the DIO driver, then probes the internal Topcat address by safely reading ID bytes. DIO probe requests the device memory resource, maps DIO-II devices if needed, and calls `hpfb_init_one()`. Initialization reads framebuffer offset/address, performs Catseye-specific setup when needed, reads geometry and planes, maps framebuffer memory, detects active plane mask, enables planes, clears the screen, allocates the cmap, and registers fbdev. Remove unregisters, unmaps, releases resources, and deallocates cmap.

## Dependencies
The file depends on m68k HP300/DIO infrastructure, fbdev, big-endian MMIO helpers, `copy_from_kernel_nofault()` for internal detection, and Topcat/Catseye register conventions.

## Integration points
DIO IDs match low/high-resolution Catseye, monochrome Catseye, and Topcat. Internal framebuffer detection uses fixed HP300 addresses. fbdev integration is through direct `fb_info` registration, pseudocolor cmap sizing from hardware plane count, and cfb imageblit for images.

## Risks
Only one global framebuffer instance is represented. Hardware initialization includes Catseye "magic" register writes copied from historical behavior. Busy waits on blitter and colormap status have no timeout. The internal framebuffer path requests memory but cleanup is tied to module/DIO teardown patterns, so multi-device changes would need careful resource ownership.

## Test/build signals
Build requires HP300/DIO support. Runtime signals include detection logs for internal or DIO Topcat/Catseye, geometry logs, successful cmap allocation, visible cleared screen, working color register writes, blitter fill/copy behavior, and blank control through `TC_NBLANK`.
