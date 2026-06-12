# Research: sources/linux/drivers/video/fbdev/cg6.c

## Purpose
`cg6.c` is the fbdev platform driver for Sun CGsix/GX/GXplus/TGX framebuffers. It supports 8-bit pseudocolor framebuffer access plus hardware-accelerated fill, copy, and monochrome image blit operations through CG6 FBC registers.

## Important APIs/Data Structures
The driver defines MMIO layouts for the transform engine (`struct cg6_tec`), timing/cursor controller (`struct cg6_thc`), frame buffer controller (`struct cg6_fbc`), Brooktree DAC (`struct bt_regs`), and per-device state (`struct cg6_par`). Constants describe hardware block offsets, FHC revision/configuration bits, FBC mode fields, and THC video/cursor bits.

Important functions include `cg6_sync()`, `cg6_fillrect()`, `cg6_copyarea()`, `cg6_imageblit()`, `cg6_setcolreg()`, `cg6_blank()`, `cg6_bt_init()`, `cg6_chip_init()`, and platform probe/remove.

## Control Flow
Probe allocates `fb_info`, fills OF geometry, maps FBC/TEC/THC/DAC/FHC and framebuffer RAM, sets fbdev acceleration flags, initializes the DAC and chip state, unblanks video, allocates and applies a color map, derives a descriptive fixed ID from FHC revision/CPU/memory, and registers the framebuffer. If a `dblbuf` OF property exists, the mapped framebuffer length is multiplied.

Accelerated drawing paths lock the device, wait for FBC idle with `cg6_sync()`, program ALU/masks/coordinates, and trigger the relevant draw/blit/font register. `cg6_imageblit()` falls back to generic `cfb_imageblit()` for depths above 1. Pan-display is unsupported but hides the hardware cursor when switching out of graphics mode.

## Dependencies
The driver depends on fbdev acceleration hooks, OF platform devices, SBUS framebuffer helpers, Sun fbio constants, `sbuslib.h`, and SPARC MMIO accessors.

## Integration Points
OF nodes named `cgsix` and `cgthree+` bind to the driver. Userspace uses standard fbdev operations, mmap for CG6 legacy regions, and Sun ioctl compatibility. The console and fbcon can use the accelerated fill/copy/image operations advertised in `info->flags`.

## Risks
Hardware acceleration sequences depend on exact register ordering and busy polling; bad hardware or missed idle conditions could hang until loop limits expire. `cg6_fillrect()` notes that ROP_XOR is not handled. The image blit path assumes 1-bit font data layout and manually advances source bytes. Older FHC revisions require workaround bits that are encoded as magic values. Mmap exposes multiple hardware blocks to userspace.

## Test/Build Signals
Build needs SPARC/SBUS fbdev support. Runtime validation should cover probe on GX/TGX variants, color-map updates, blank/unblank, accelerated rectangle fill, copy area, monochrome and non-monochrome image blits, fb sync timeout behavior, `dblbuf` sizing, mmap entries, and legacy `FBTYPE_SUNFAST_COLOR` ioctls.
