# Research: sources/linux/drivers/video/fbdev/tgafb.c

## Purpose
`tgafb.c` is the fbdev driver for DEC 21030 TGA/SFB+ framebuffers on PCI and TurboChannel buses. It supports 8-plane pseudocolor cards and 24-plane direct-color cards, including accelerated fill, copy, and image blit paths.

## Important APIs/Data Structures
The driver uses `struct tga_par` and register constants from `<video/tgafb.h>` to track the device, mapped memory base, framebuffer base, register base, card type, chip revision, and pseudo palette. `tgafb_ops` provides mode validation, hardware mode programming, color register updates, blanking, pan-display reset, and accelerated drawing operations.

The PCI and TC front ends call common `tgafb_register()`/`tgafb_unregister()` logic. Static presets in `tgafb_set_par()` and `tgafb_register()` choose deep/rasterop/mode/base settings and framebuffer offsets for `TGA_TYPE_8PLANE`, `TGA_TYPE_24PLANE`, and `TGA_TYPE_24PLUSZ`.

## Control Flow
Initialization registers the PCI driver and, if that succeeds, the TC driver, after honoring `tgafb` fb options. PCI probe first removes conflicting apertures, then delegates to common registration. Common registration enables PCI devices where needed, allocates `fb_info`, reserves and maps the device memory window, reads the TGA type and revision, fills private pointers and fbdev operations, picks a default mode (`640x480@60` for PCI or `1280x1024@72` for TC), initializes fixed info, finds a valid mode, allocates a color map, programs hardware through `tgafb_set_par()`, and registers the framebuffer.

Mode setting programs timing, PLL, raster/deep registers, and base address for the detected card type. Drawing routines dispatch to specialized 8 bpp or 32 bpp paths for image blit, rectangle fill, and copy. Pan-display is used to reset the base address after graphics-mode switches.

## Dependencies
The driver depends on PCI, optional TurboChannel support, aperture helpers for PCI, fbdev core, selection/font-related helpers for image paths, low-level MMIO accessors, and DEC TGA register definitions from `<video/tgafb.h>`.

## Integration Points
PCI matching uses DEC TGA device ids; TC matching uses DEC PMAGD identifiers. The module exposes `mode:` parsing for built-in options. Standard fbdev consumers get accelerated operations and direct framebuffer mmap through default IOMEM operations. Unregister releases color maps, unmaps device memory, releases bus memory regions, and frees `fb_info`.

## Risks
The init sequence only registers TC if PCI registration returns success, which can affect TC-only builds or systems depending on configuration behavior. Mode validation is strict: virtual resolution must equal visible resolution, line width must be 8-byte aligned for acceleration, and only non-interlaced modes are accepted. Preset arrays contain invalid placeholders for unsupported type indexes, so type decoding must be correct. Acceleration paths are hardware-specific and split by depth, raising endian and alignment risk.

## Test/Build Signals
Build should cover PCI-only, TC-only, and combined configurations. Runtime checks should include TGA type detection, PCI and TC registration/unregistration, default and `mode:` selected modes, PLL programming, 8-plane and 24-plane color handling, blanking, pan-display base reset, accelerated image/fill/copy operations at aligned widths, and cleanup after failed map/register paths.
