# Research: sources/linux/drivers/video/fbdev/fm2fb.c

## Purpose
`fm2fb.c` implements fbdev support for Amiga Zorro BSC FrameMaster II and Helfrich Rainbow II boards. These are simple 32 bpp truecolor framebuffers with fixed PAL/NTSC-style modes and a small control register for video enable, interlace, complement, and ROM selection.

## Important APIs/Data Structures
`FRAMEMASTER_SIZE`, `FRAMEMASTER_REG`, and `FRAMEMASTER_*` constants describe the 2 MiB Zorro aperture and control bits. `fb_fix` is the fixed packed-pixel truecolor description with 768-pixel line length and MMIO at the final control-register bytes.

`fb_var_modes[]` contains the supported PAL and NTSC mode templates. `fm2fb_ops` provides default IOMEM operations, `fm2fb_setcolreg()`, and `fm2fb_blank()`.

## Control Flow
Module init parses `video=fm2fb` options for `pal` or `ntsc`, then registers a Zorro driver. Probe requests the Zorro device, allocates `fb_info` with pseudo-palette space, allocates a cmap, maps the 2 MiB aperture, points `fm2fb_reg` at the control register, writes EBU-style color bars into the framebuffer, unblanks the display, chooses a default PAL mode if none was requested, fills fbdev fields, and registers the framebuffer.

Blanking writes the control register with ROM access always selected and display/nonlace bits added when unblanking. Setcolreg updates only the first 16 pseudo-palette entries for truecolor console use.

## Dependencies
The driver depends on Amiga Zorro bus support, fbdev, kernel I/O mapping, and default IOMEM fb helpers. It assumes the board presents framebuffer memory directly in its Zorro resource.

## Integration Points
Zorro product IDs bind the driver to FrameMaster II and Rainbow II hardware. fbcon uses the registered truecolor framebuffer with generic IOMEM read/write and drawing behavior.

## Risks
The hardware has fixed timings, so mode flexibility is minimal. Probe writes color bars directly through a pointer derived from the physical start address, while the mapped kernel pointer is also available; this relies on platform address semantics. The comments warn that scrolling is extremely slow over the 16-bit Zorro2 bus. There is no remove path in this legacy driver.

## Test/Build Signals
Build signals require Zorro and fbdev support. Runtime signals include successful Zorro probe, visible color bars followed by fbcon takeover, working `pal`/`ntsc` option selection, correct 32 bpp pseudo-palette colors, and blank/unblank toggling the video output.
