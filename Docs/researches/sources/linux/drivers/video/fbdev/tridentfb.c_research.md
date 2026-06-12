# Research: sources/linux/drivers/video/fbdev/tridentfb.c

## Purpose
`tridentfb.c` is the PCI fbdev driver for a broad set of Trident Cyber, Blade, Image, TGUI, and XP graphics chips. It handles mode setting, flat-panel/CRT output configuration, optional DDC probing, memory sizing, panning, and several chip-family-specific 2D acceleration engines.

## Important APIs/Data Structures
`struct tridentfb_par` stores MMIO and framebuffer mappings, PCI device id, chip revision, mode/output state, pseudo palette, acceleration function pointers, and I2C adapter data. Global module parameters configure `mode_option`, default `bpp`, acceleration disablement, panel centering/stretching, forced flat-panel/CRT, memory size overrides, memory-difference quirks, and native panel width.

The driver defines per-family helpers for chip identification (`is_blade()`, `is_xp()`, `iscyber()`, etc.), DDC bit banging, acceleration initialization/wait/fill/copy/image blit for Blade, XP, Image, and TGUI engines, VGA/CRTC indexed register access, clock programming, memory-size probing, native panel detection, mode validation, and fbdev operations in `tridentfb_ops`.

## Control Flow
Module initialization parses built-in options, honors modesetting disablement, and registers the PCI driver. Probe enables PCI, reserves/maps MMIO and framebuffer resources, initializes private state, enables MMIO, determines chip/memory/output characteristics, sets acceleration function pointers unless disabled, selects an initial mode from command-line, EDID, or defaults, allocates a color map, programs the hardware through `tridentfb_set_par()`, registers the framebuffer, and stores drvdata.

`tridentfb_check_var()` validates requested mode, memory footprint, bpp, and clock constraints. `tridentfb_set_par()` unlocks CRTC registers, programs timing, pixel clock, line width, framebuffer start, color depth, shadow/panel options, and acceleration setup. fbdev draw hooks fall back to generic cfb helpers when acceleration is unavailable or unsuitable; otherwise they call the selected family-specific engine callbacks and `tridentfb_sync()` waits for completion.

## Dependencies
The file depends on PCI, aperture conflict handling, fbdev core, default IOMEM helpers, generic cfb drawing fallbacks, VGA-style I/O/register access, i2c-algo-bit/DDC support when configured, and chip constants encoded locally. It uses both MMIO and port I/O depending on the register block.

## Integration Points
The PCI id table binds many Trident device ids and the module alias `cyblafb`. fbdev userspace receives standard mmap/read/write plus optional accelerated fill/copy/image operations. Module parameters and built-in options provide compatibility with older boot-time configuration names, including deprecated `mode`. DDC integration can feed monitor modes into fbdev mode selection.

## Risks
The driver supports many related but not identical chips, so family detection controls both register programming and acceleration callback selection. Forced panel/CRT and native-width settings can conflict with probed hardware. Memory-size detection has override and quirk parameters, and wrong sizing can allow invalid modes or truncate visible memory. Acceleration engines use different command formats and wait conditions; missed waits can corrupt drawing. Mode and clock programming touch legacy VGA registers with chip-specific protection/unlock behavior.

## Test/Build Signals
Build should exercise configurations with and without DDC/I2C support. Runtime validation should cover representative Blade, XP, Image, TGUI, Cyber, and flat-panel devices; memory-size override paths; EDID and command-line mode selection; 8/16/24/32 bpp validation; center/stretch options; panning; blanking; accelerated and non-accelerated fill/copy/image blit; sync waits; and PCI remove cleanup.
