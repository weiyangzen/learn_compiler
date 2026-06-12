# Research: sources/linux/drivers/video/fbdev/arkfb.c

## Purpose
`arkfb.c` implements a PCI fbdev driver for ARK 2000PV graphics boards with an ICS 5342 RAMDAC. It provides VGA/SVGA mode setting, RAMDAC clock programming, palette handling, panning, tile text support, suspend/resume, and accelerated-ish custom drawing paths for selected 4 bpp formats.

## Important APIs/Data Structures
`struct arkfb_info` stores memory clock state, write-combine cookie, DAC object, saved VGA state, open lock/refcount, and pseudo-palette. `arkfb_formats[]` defines accepted fbdev formats from VGA text mode through 4/8/16/24/32 bpp pixel modes. `ark_timing_regs` and its `vga_regset` arrays map fbdev timing fields to ARK CRT controller registers. `struct dac_ops` and `struct dac_info` abstract RAMDAC mode/frequency programming; `ics5342_init()` supplies the implementation. `arkfb_ops` wires fbdev open/release, I/O memory operations, check/set mode, colormap, blank, pan, drawing, mmap, and `svga_get_caps`.

## Control Flow
`arkfb_init()` checks `fb_modesetting_disabled("arkfb")`, accepts a built-in mode option, and registers a PCI driver. Probe removes conflicting apertures, ignores non-primary VGA devices, allocates `fb_info`, enables PCI, reserves regions, initializes the ICS 5342 RAMDAC, maps BAR0 write-combined, derives VGA I/O base, estimates framebuffer size from a sequencer register, finds the startup mode, allocates a 256-entry cmap, registers the framebuffer, stores drvdata, and enables write combining. `arkfb_open()` saves VGA mode/fonts/cmap on first open; `arkfb_release()` restores VGA and default DAC mode on last close. `arkfb_check_var()` matches supported formats, aligns virtual width, checks memory and SVGA timings, and rejects interlace. `arkfb_set_par()` programs ARK sequencer/CRTC state, RAMDAC mode, pixel clock, timings, FIFO threshold, display offset, and clears the visible screen.

## Dependencies
The driver depends on PCI, I/O ports, VGA register access, Linux SVGALIB helpers, VGASTATE save/restore, aperture conflict removal, write-combine helpers, cfb helpers, and fbdev mode/cmap APIs. Kconfig requires `FB && PCI && HAS_IOPORT && FB_TILEBLITTING` and selects `FB_SVGALIB`, `VGASTATE`, cfb helpers, I/O memory fops, and optional console font support.

## Integration Points
The PCI ID table matches vendor/device `0xEDD8:0xA099`. The framebuffer core invokes `arkfb_ops`; generic SVGALIB helpers handle timing register writes, tile operations, and capability reporting. The console layer is coordinated during suspend/resume with `console_lock()`. Module parameters `mode_option`/`mode` and `threshold` control startup mode and FIFO threshold. Aperture removal coordinates with other framebuffer or DRM owners before BAR mapping.

## Risks
The driver assumes primary VGA ownership because it lacks VGA arbitration. Memory size detection is marked FIXME and derived from hardware registers, so incorrect sizing can lead to rejected modes or overruns. Several 4 bpp image/fill helpers silently assume 8-pixel alignment. Pixel clock and RAMDAC mode programming are tightly coupled to `hmul/hdiv`; unsupported timings can leave the display unusable. PCI disable calls are commented out in error/remove paths, so resource lifecycle differs from modern PCI driver patterns.

## Test/Build Signals
Build signal is `CONFIG_FB_ARK` with SVGALIB and VGASTATE available. Probe success logs board name, PCI name, and detected RAM size after `register_framebuffer()`. Runtime checks should cover startup mode parsing, mode switches across 8/16/24/32 bpp, 4 bpp aligned drawing, palette and pseudo-palette updates, pan offsets, blanking modes, open/release VGA state restore, and suspend/resume while the framebuffer is open.
