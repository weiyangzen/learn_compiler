# Research: sources/linux/drivers/video/fbdev/sunxvr1000.c

## Purpose
`sunxvr1000.c` is a small sparc64 fbdev platform driver for Sun XVR-1000 devices exposed as Open Firmware nodes named `SUNW,gfb`. It presents firmware-provided framebuffer memory as a simple packed-pixel fbdev surface.

## Important APIs/Data Structures
`struct gfb_info` stores the `fb_info`, framebuffer virtual and physical base, OF node, width, height, depth, framebuffer size, and pseudo palette. `gfb_get_props()` reads `width`, `height`, and `depth` properties. `gfb_set_fbinfo()` fills fixed and variable fbdev fields, assigns `gfb_ops`, and allocates a 256-entry color map.

The fbdev operations are intentionally minimal: `gfb_ops` uses `FB_DEFAULT_IOMEM_OPS` and `gfb_setcolreg()` to update the 16-entry pseudo palette for true-color-style console colors.

## Control Flow
`gfb_init()` exits if fb options disable the driver, then registers a platform driver. `gfb_probe()` allocates `fb_info`, records the OF node, takes framebuffer BAR/resource index 6 as the physical base, validates OF geometry, uses a fixed 16384-byte line length, maps framebuffer memory with `of_ioremap()`, populates `fb_info`, registers the framebuffer, and stores drvdata.

There is no remove path in this file because the driver is registered by `device_initcall()` with bind attributes suppressed, matching the firmware-attached boot-display style.

## Dependencies
The driver depends on fbdev core, Linux platform devices, Open Firmware property helpers, and OF resource mapping. It uses no chip-specific register programming beyond mapping resource 6.

## Integration Points
The OF match table binds nodes named `SUNW,gfb`; the driver name and fb option namespace are `gfb`. Userspace sees a regular fbdev device with default I/O-memory read, write, draw, and mmap operations. The fixed line length is part of the userspace ABI through `info->fix.line_length`.

## Risks
The code assumes framebuffer resource index 6 and a 16384-byte pitch regardless of resolution. Missing or wrong OF `width`/`height` properties abort probe, while unusual `depth` values only affect visual selection and bits-per-pixel fields. There is no explicit cleanup path after successful registration, so this is not designed for dynamic unbind.

## Test/Build Signals
Build needs sparc64 OF platform framebuffer support. Runtime validation should confirm OF binding to `SUNW,gfb`, correct resource 6 mapping, registered framebuffer dimensions, 16384-byte stride, color format/pseudo-palette behavior at 24 or 32 bpp, and successful fbdev mmap/read/write through default IOMEM ops.
