# Research: sources/linux/drivers/video/fbdev/tdfxfb.c

## Purpose
`tdfxfb.c` is the PCI fbdev driver for 3Dfx Banshee, Voodoo3, and Voodoo5 devices. It initializes VGA/SST-style registers, exposes the linear framebuffer, supports optional hardware acceleration and hardware cursor paths, and can use I2C/DDC to pick an initial monitor mode.

## Important APIs/Data Structures
The file provides default `tdfx_fix` and `tdfx_var` screeninfo templates and uses `struct tdfx_par` from `<video/tdfx.h>` for register base, I/O base, palette, cursor/I2C state, max pixel clock, and write-combining cookie. `tdfxfb_ops` includes check/set mode, setcolreg, blank, pan-display, optional accelerated fill/copy/imageblit, optional cursor support, and default IOMEM mmap/read/write helpers.

Important helper groups include VGA indexed register access (`seq_*`, `crt_*`, `gra_*`, `att_*`), Banshee register access (`tdfx_inl()`, `tdfx_outl()`), FIFO/idle waiting, PLL calculation, register programming through `do_write_regs()`, framebuffer-size probing, DDC/I2C bit-bang setup, and mode validation.

## Control Flow
`tdfxfb_init()` honors global modesetting disable and built-in `tdfxfb` options, then registers the PCI driver. Probe removes conflicting apertures, enables PCI, allocates `fb_info`, identifies the card, reserves and maps register BAR0, computes and reserves framebuffer BAR1 size, maps framebuffer write-combined, reserves VGA I/O BAR2, optionally adds WC/MTRR state, configures fbdev ops/flags, reserves cursor memory, optionally creates I2C buses and reads EDID, chooses a mode, expands virtual Y to fit framebuffer memory, allocates the color map, registers the framebuffer, and stores drvdata.

Mode setting validates pixel-clock/depth/memory constraints, computes timing/register values, writes VGA and 3Dfx registers, updates `fix.line_length`, and configures panning/wrapping. Accelerated operations program the 2D engine after waiting for FIFO/idle. Removal unregisters fbdev, deletes I2C adapters, removes write-combining state, unmaps regions, releases I/O and memory reservations, deallocates the color map, and releases `fb_info`.

## Dependencies
The driver depends on PCI, aperture conflict removal, fbdev modelist/EDID helpers, architecture write-combining APIs, VGA register constants, `<video/tdfx.h>`, optional `CONFIG_FB_3DFX_ACCEL`, optional `CONFIG_FB_3DFX_I2C`, and optional fb cursor support.

## Integration Points
The PCI id table binds Banshee, Voodoo3, and Voodoo5 display-class devices. Module parameters include `hwcursor`, `mode_option`, and `nomtrr`; built-in parsing also recognizes `nopan`, `nowrap`, and cursor/mode options. fbcon benefits from acceleration flags when compiled in, and monitor selection can flow from DDC EDID into fbdev modelists.

## Risks
Hardware programming spans legacy VGA I/O registers and memory-mapped 3Dfx registers, so ordering and barriers matter. The framebuffer-size probe and cursor-memory reservation adjust `smem_len`, which can make virtual resolution invalid. Optional acceleration and I2C code create multiple build variants. The `nowrap` path is marked not implemented, and defaults disable wrapping. Mode validation must prevent pixel-clock, pitch, and memory overflows before registers are programmed.

## Test/Build Signals
Build should be checked with acceleration and I2C both enabled and disabled. Runtime validation should cover each PCI id, BAR reservation/mapping failures, framebuffer-size detection, EDID-selected and command-line modes, 8/16/24/32 bpp palette/direct-color setup, panning, blank/unblank, accelerated fill/copy/image blit, cursor enable/disable, write-combining cleanup, and remove/unload.
