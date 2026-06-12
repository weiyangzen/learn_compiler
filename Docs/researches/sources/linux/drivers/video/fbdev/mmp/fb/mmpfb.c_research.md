# Research: sources/linux/drivers/video/fbdev/mmp/fb/mmpfb.c

## Purpose

`mmpfb.c` is the fbdev frontend for the Marvell MMP display framework. It allocates framebuffer memory, translates fbdev modes and pixel formats into MMP path/overlay settings, and exposes standard framebuffer operations.

## Important APIs/Data Structures

`struct mmpfb_info` stores the fbdev object, selected `fb_videomode`, pixel format, DMA buffer address, MMP path, MMP overlay, pseudo-palette, and output format. Important helpers convert between fb bitfields and MMP pixel formats, and between `fb_videomode` and `struct mmp_mode`. `mmpfb_ops` implements blank, check_var, set_par, setcolreg, and pan_display.

## Control Flow

Probe consumes `struct mmp_buffer_driver_mach_info` platform data, allocates `fb_info`, finds the named path with `mmp_get_path()`, obtains an overlay, sets the DMA fetch ID, loads modelist data from the path, allocates coherent framebuffer memory, powers on the overlay when modes exist, initializes fbdev metadata, and registers the framebuffer. `set_par` updates pixel format and mode, programs the path mode, window, and scanout address. Blank toggles overlay/path power through the hardware ops.

## Dependencies

The file depends on fbdev core, DMA coherent allocation, platform devices, `video/mmp_disp.h` path/overlay APIs, and local `mmpfb.h` state definitions.

## Integration Points

It integrates with `mmp/core.c` for path lookup and `mmp_ctrl.c` overlay/path ops for actual register programming. Platform data names the path, overlay, default pixel format, and DMA fetch ID. User space interacts through standard fbdev APIs and panning.

## Risks

Probe has no remove callback, so allocated framebuffer resources are not released by a matching driver remove path in this file. Pseudocolor palette programming is marked TODO. `mmpfb_check_var()` rejects 8 bpp even though pixel-format conversion has pseudocolor support. Mode matching silently falls back to best mode when exact matching fails.

## Test/Build Signals

Build signals include `CONFIG_MMP_FB` with fb I/O memory helpers. Runtime signals include successful path/overlay lookup, coherent framebuffer allocation, modelist conversion, `/dev/fb*` registration, visible scanout, working panning, and blank/unblank toggling the overlay.
