# Research: sources/linux/drivers/video/fbdev/core/Makefile

## Purpose
This Makefile assembles the fbdev core objects and conditionally builds helper modules. It maps Kconfig symbols to the central `fb.o` aggregate and to standalone drawing, file-operation, DDC, and svgalib helper objects.

## Important APIs and Data Structures
The main build artifact is `fb.o`, built from `fb_info.o`, `fbmem.o`, `fbcmap.o`, `modedb.o`, `fbcvt.o`, and `fb_cmdline.o`, with conditional additions for backlight/monitor helpers, deferred I/O, legacy device interfaces, framebuffer console, logo display, and rotation/tileblitting. Standalone `obj-*` entries build `cfbfillrect.o`, `cfbcopyarea.o`, `cfbimgblt.o`, `fb_io_fops.o`, `sys*` helpers, `fb_sys_fops.o`, `svgalib.o`, and `fb_ddc.o`.

## Control Flow
The file has build-time control flow through `ifdef CONFIG_FB` and `ifeq` blocks. `FRAMEBUFFER_CONSOLE` adds console rendering code; `FB_TILEBLITTING` and `FRAMEBUFFER_CONSOLE_ROTATION` add optional fbcon variants; `CONFIG_LOGO` adds logo rendering into `fb.o`.

## Dependencies
It depends directly on Kconfig symbols from the core Kconfig and global console/logo configuration. Object groupings must match symbol visibility and exported helper references in the corresponding C files.

## Integration Points
Driver Kconfig choices select helper symbols that cause this Makefile to build the matching implementation. Core initialization code compiled into `fb.o` calls into internal pieces declared in `fb_internal.h`.

## Risks
Moving an object between `fb-y` and standalone `obj-*` changes symbol availability and module boundaries. Omitting a conditional object can break link-time references, while over-including legacy interfaces can expose `/dev/fb*` when a minimal framebuffer console-only build was intended.

## Test and Build Signals
Useful signals are successful builds for configurations with `FB_CORE` only, `FB_DEVICE`, `FRAMEBUFFER_CONSOLE`, `CONFIG_LOGO`, I/O-memory helpers as modules, system-memory helpers as modules, and DDC as a module. Link errors around `fb_*` internal symbols usually indicate Makefile/Kconfig mismatch.
