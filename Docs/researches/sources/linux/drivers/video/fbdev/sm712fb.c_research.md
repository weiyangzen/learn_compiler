# Research: sources/linux/drivers/video/fbdev/sm712fb.c

## Purpose
`sm712fb.c` implements a PCI fbdev driver for Silicon Motion SM710, SM712, and SM720 display chips. It maps the device framebuffer/MMIO aperture, selects a fixed table-driven VGA mode, programs sequencer/CRTC/graphics/attribute/video-processor registers, exposes fbdev read/write/draw/mmap operations, and handles basic DPMS and PCI suspend/resume.

## Important APIs/Data Structures
`struct smtcfb_screen_info` stores boot-option-selected width, height, and depth. `struct smtcfb_info` stores the PCI device, `fb_info`, chip ID/revision, mapped linear framebuffer and register blocks, current dimensions/refresh, and a 17-entry pseudo-palette. `smtcfb_var` and `smtcfb_fix` provide defaults, `vesa_mode_table` maps legacy `0x3xx` mode strings to dimensions, and `vgamode[]` contains `struct modeinit` register tables for supported resolutions and bpp values. `smtcfb_ops` binds check/set mode, colormap, blanking, generated IOMEM draw helpers, custom read/write byte-swapping paths, and mmap helpers.

## Control Flow
`sm712fb_init()` checks `fb_modesetting_disabled()`, parses `video=sm712fb:` options with `fb_get_options()`, maps VESA mode strings through `sm7xx_vga_setup()`, and registers the PCI driver. Probe removes conflicting firmware apertures, enables the PCI device, requests BAR0, allocates `fb_info` plus `smtcfb_info`, initializes chip state, detects VRAM, maps SM710/SM712 or SM720 register/framebuffer layouts, initializes clock/burst registers, probes default or requested resolution, maps screen memory, clears the framebuffer, and registers fbdev. `smtcfb_setmode()` normalizes bpp-specific visual, line length, and bitfields, then calls `smtc_set_timing()` to write the matching `vgamode[]` register table.

## Dependencies
The driver depends on PCI, fbdev, aperture conflict removal, console suspend locking, I/O port access for `sm7xx_init_hw()` and SM720 VRAM probing, and the local `sm712.h` register helpers. It uses fbdev default IOMEM draw/mmap helpers, but overrides read/write to handle big-endian swapping via `big_swap()`. It also relies on mode tables matching the hardware and on BAR0 containing both framebuffer and MMIO windows at chip-specific offsets.

## Integration Points
fbdev integration occurs through one registered `fb_info`, a pseudo-palette stored in `smtcfb_info::colreg`, and fixed packed-pixel visuals for 8, 16, 24, or 32 bpp. Boot options are the only mode-selection interface; there is no dynamic mode database search. PCI IDs cover vendor `0x126f` devices `0x710`, `0x712`, and `0x720`. Suspend/resume uses `fb_set_suspend()` and replays low-level initialization plus `smtcfb_setmode()`.

## Risks
Mode support is constrained to the hard-coded `vgamode[]` table; unsupported resolutions can pass `smtc_check_var()` but fail to find matching register programming. SM710/SM712 VRAM is assumed to be 4 MiB even though comments acknowledge possible 2 MiB hardware, which can overrun older laptops. Several source lines are duplicated in this tree, including the CRTC loop line, which should be checked during compilation. Global `smtc_regbaseaddress` and mutable `sfb->lfb` offsets make unmap/error paths sensitive to chip-specific address adjustments. Endian-specific macros in the header are nontrivial and affect 32 bpp mapping and user read/write data.

## Test/Build Signals
Build signal is successful compilation with fbdev PCI support and the local header. Probe-time signals include successful aperture removal, PCI enable, BAR0 reservation, nonzero VRAM detection, MMIO/framebuffer mapping, framebuffer clear, and the final SM chip/revision mode message. Runtime signals include correct output for each supported table mode, correct 8 bpp DAC palette programming and 16/24/32 pseudo-palette colors, working custom `/dev/fb` read/write byte order, DPMS blank modes changing sequencer state, and resume restoring display timings.
