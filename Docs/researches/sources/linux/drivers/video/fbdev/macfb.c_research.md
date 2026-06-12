# Research: sources/linux/drivers/video/fbdev/macfb.c

## Purpose
This file implements a generic Macintosh framebuffer driver for 68k Macs whose video modes are already established by firmware/boot data and whose palette hardware varies by model. It registers one fbdev instance using `mac_bi_data` geometry and framebuffer address, then chooses a model- or NuBus-specific CLUT programming callback where possible.

## Important APIs and Data Structures
The central fbdev entry points are `macfb_init()` and `macfb_setcolreg()` through `macfb_ops`. `macfb_defined` and `macfb_fix` hold the initial variable/fixed screen information, while the static `fb_info` and `pseudo_palette[16]` back the registered framebuffer. Palette writers include `dafb_setpalette()`, `v8_brazil_setpalette()`, `rbv_setpalette()`, `mdc_setpalette()`, `toby_setpalette()`, `jet_setpalette()`, `civic_setpalette()`, and `csc_setpalette()`. Hardware register layouts are represented by small `__iomem` structs for DAFB, V8/Brazil, RBV, Civic, CSC, and NuBus cards.

## Control Flow
`macfb_init()` parses `macfb` options, rejects non-Mac systems and models handled by Valkyrie, copies geometry/depth/stride/address from `mac_bi_data`, maps framebuffer memory, derives fbdev timing placeholders, and fills color bitfields based on bit depth. It then scans NuBus display resources to identify add-in cards. If no NuBus card owns the video address, it switches on `mac_bi_data.id` to select internal framebuffer identity, palette callback, and any CLUT register mapping. Finally it allocates a cmap and calls `register_framebuffer()`. Palette writes flow from fbdev into `macfb_setcolreg()`, which either programs indexed CLUT entries or updates the truecolor pseudo-palette.

## Dependencies
The file depends on fbdev core APIs, NuBus resource enumeration and byte/long accessors, Macintosh boot information from `asm/macintosh.h`, `ioremap()`/`iounmap()`, interrupt masking around palette register sequences, and boot option parsing through `fb_get_options()`.

## Integration Points
It integrates with the Linux fbdev console as a simple packed-pixel framebuffer. Model detection integrates with Macintosh platform IDs and NuBus display resource metadata. The `inverse` option delegates to `fb_invert_cmaps()`, while `vidtest` enables experimental CLUT access for some LC/Color Classic paths.

## Risks
Most register addresses and palette protocols are hard-coded per vintage hardware family, and several comments describe guesses or incomplete knowledge. DAFB programming relies on sequential CLUT state and a static `lastreg`, so out-of-order cmap updates need reset/replay handling. Some models intentionally lack palette support. `macfb_setup()` contains a duplicated `vidtest = 1` assignment. Failure paths must unmap both framebuffer and CLUT mappings.

## Test and Build Signals
Build coverage requires `CONFIG_FB` plus m68k Macintosh/NuBus support. Runtime signals are successful registration with logs showing framebuffer address, mode, line length, and hardware ID. Useful checks include booting representative internal and NuBus models, setting 2/4/8 bpp palettes, verifying pseudo-palette colors at 16/24/32 bpp, and confirming unsupported depths fail with `-EINVAL`.
