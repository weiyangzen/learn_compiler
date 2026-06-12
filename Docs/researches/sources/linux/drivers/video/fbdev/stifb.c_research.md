# Research: sources/linux/drivers/video/fbdev/stifb.c

## Purpose
`stifb.c` is the fbdev driver for HP PA-RISC STI/NGLE graphics adapters. It bridges the STI firmware-discovered graphics ROMs to Linux framebuffer devices and supports several HP workstation cards, including CRX, CRX24, HCRX, Artist, Visualize EG, Timber, and related grayscale or dual-head variants.

## Important APIs/Data Structures
The main private state is `struct stifb_info`, which ties a `struct fb_info` to an STI ROM (`struct sti_struct`), the NGLE graphics id, device-specific ROM data, and a 16-entry pseudo palette. `video_setup_t` and `ngle_rom_t` model firmware/device timing and visible-size metadata used during setup.

The exported fbdev behavior is in `stifb_ops`: `stifb_check_var()`, `stifb_setcolreg()`, `stifb_blank()`, accelerated `stifb_fillrect()` and `stifb_copyarea()`, generic `cfb_imageblit()`, default I/O memory read/write, and mmap helpers. Hardware helper routines program NGLE registers through `READ_BYTE`, `READ_WORD`, `WRITE_BYTE`, and `WRITE_WORD` wrappers over GSC MMIO.

## Control Flow
Module initialization parses `stifb=` options, finds STI ROMs through `sti_get_rom()`, initializes the default console graphics device first, then registers the remaining ROMs. `stifb_init_fb()` allocates `fb_info`, validates the graphics id, derives resolution from STI firmware, reads NGLE ROM data where available, selects depth, maps framebuffer memory, allocates the color map, initializes the display hardware, reserves framebuffer/MMIO regions, and registers the framebuffer.

Display initialization calls `SETUP_FB()`, HCRX-specific setup, plane reset routines, attribute-plane setup, overlay cleanup where applicable, and finally unblanks the display. Runtime fbdev calls reject mode changes that alter the firmware-selected geometry, write palette entries into image color-map registers, blank/unblank through card-specific register sequences, and use hardware block operations for simple copy/fill paths when supported.

## Dependencies
The file depends on Linux fbdev core, cfb software rendering helpers, I/O resource reservation, PA-RISC GSC accessors, HP STI firmware data from `<video/sticore.h>`, and HP-UX-compatible graphics ioctl definitions. It is tightly coupled to STI ROM discovery and the NGLE register layout encoded as local constants and helper macros.

## Integration Points
The driver registers through `module_init(stifb_init)` and `module_exit(stifb_cleanup)`, but for built-in kernels also honors `__setup("stifb=", stifb_setup)`. It stores `fb_info` on `sti->dev` with `dev_set_drvdata()` for cleanup. fbcon and userspace interact via standard fbdev device nodes; the kernel command line can disable the driver or provide per-ROM bpp preferences with `stifb=off` and `stifb=bpp:<...>`.

## Risks
Most hardware programming uses undocumented magic register values and device-specific paths, so small ordering changes can break real hardware. HCRX 24-bit detection and double-buffer rejection depend on firmware names and region layout. The driver only supports fixed modes and rejects geometry/depth changes, which is safe but limits userspace expectations. Some TODOs remain explicit: untested 1 bpp fallback, missing hardware cursor, and incomplete acceleration. Cleanup assumes registered STI devices retained their drvdata and reserved regions.

## Test/Build Signals
Build validation needs PA-RISC STI framebuffer configuration with fbdev enabled. Runtime signals include successful STI ROM enumeration, expected `fb_info()` device line, correct fixed mode/depth selection for each adapter id, palette updates in 8-bit and direct-color modes, blank/unblank, accelerated fill/copy, generic image blit, mmap/read/write behavior, `stifb=off`, and bpp preference handling on 24-bit HCRX hardware.
