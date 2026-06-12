# Research: sources/linux/drivers/video/fbdev/grvga.c

## Purpose
This file implements an fbdev platform driver for the Aeroflex Gaisler GRLIB SVGACTRL framebuffer controller. It supports fixed mode tables or a custom mode string, optional external framebuffer memory, allocated framebuffer memory, palette programming, and y-panning.

## Important APIs/data structures
- `struct grvga_regs` maps controller registers for status, timing, framebuffer base, clock vectors, and CLUT.
- `struct grvga_par` stores the mapped registers, truecolor pseudo palette, selected clock index, and whether framebuffer memory was allocated by the driver.
- `grvga_modedb[]` provides several 640x480 to 1024x768 modes.
- `grvga_check_var()` normalizes bpp, validates memory fit, and requires the requested pixclock to match one of four hardware clock-vector registers.
- `grvga_set_par()`, `grvga_setcolreg()`, and `grvga_pan_display()` program timing/status, palette/pseudo-palette, and framebuffer base.

## Control flow
Probe parses `grvga` fb options for a mode, `custom` timings, `addr`, and `size`. It maps controller registers from the platform resource, allocates a colormap, finds a mode if requested, determines framebuffer size, either maps a provided physical framebuffer or allocates DMA-capable pages and maps them for the device, clears memory, initializes `fb_info`, registers fbdev, writes the framebuffer base, and enables the controller. Remove unregisters, deallocates cmap, unmaps registers, frees or unmaps framebuffer memory, and releases fb_info.

## Dependencies
The file depends on platform devices, OF matching, DMA mapping, fbdev, GRLIB register layout, memory-region management, and raw MMIO accessors. It uses `fb_get_options()` for boot/module configuration and `fb_find_mode()` for standard mode parsing.

## Integration points
OF matching accepts names `GAISLER_SVGACTRL` and `01_063`. fbdev integration includes partial y-pan acceleration flags and `FB_DEFAULT_IOMEM_OPS`. The custom option string is an integration point for firmware or boot configuration that cannot use the built-in mode table.

## Risks
The custom parser splits on spaces but is called with the entire option token, so exact boot syntax matters. Allocated framebuffer pages are marked reserved but remove frees with `kfree()` rather than undoing page reservations or DMA unmapping in the visible code. Clock validation only accepts exact matches to hardware clock-vector register values. Raw register struct layout assumes device endianness and alignment match the CPU accessors.

## Test/build signals
Runtime signals include OF probe, successful register mapping, clock-vector match for the chosen pixclock, valid CLUT writes in 8 bpp, y-pan updates changing `fb_pos`, and a visible enabled framebuffer after status bit programming.
