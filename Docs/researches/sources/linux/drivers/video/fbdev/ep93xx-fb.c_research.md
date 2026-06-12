# Research: sources/linux/drivers/video/fbdev/ep93xx-fb.c

## Purpose
This file implements the Cirrus Logic EP93xx framebuffer driver. It programs EP93xx raster timing, pixel mode, framebuffer DMA address, palette/LUT state, blanking, and DMA-backed video memory.

## Important APIs/Data Structures
`struct ep93xx_fbi` stores platform machine info, clock, MMIO resource/base, and a 256-entry pseudo palette. The main callbacks are `ep93xxfb_check_var()`, `ep93xxfb_set_par()`, `ep93xxfb_blank()`, `ep93xxfb_setcolreg()`, and `ep93xxfb_mmap()`. Platform data `struct ep93xxfb_mach_info` supplies board flags and optional setup, teardown, and blank hooks.

## Control Flow
Probe requires platform data, allocates `fb_info`, allocates the colormap and write-combined DMA video memory, maps raster registers, finds a video mode, calls board setup, validates the mode, obtains the clock, programs timings and framebuffer registers, enables the clock, and registers fbdev. `set_par` sets the pixel clock, timing registers, line length, screen page, and attributes. `blank` disables the display bit and clock on blank and re-enables both on unblank. Remove unregisters the framebuffer, disables the clock, frees video memory and colormap, calls board teardown, and releases the fb_info.

## Dependencies
The driver depends on EP93xx platform data, platform-device resources, DMA mapping helpers, clocks, raw MMIO accessors, and fbdev core helpers. It intentionally does not request the MMIO region because it shares register space with the EP93xx backlight driver.

## Integration Points
Boards instantiate an `ep93xx-fb` platform device with machine data. Fbcon and userspace access the registered framebuffer. The mmap path maps the DMA framebuffer memory with write-combining.

## Risks
`ep93xxfb_check_var()` writes hardware pixel mode while nominally validating a mode, so callers expecting no hardware side effects during check can be surprised. The optional bit-27 screen-page erratum check can make video-memory allocation fail depending on DMA placement. The shared register-space comment relies on the backlight driver not touching framebuffer registers.

## Test/Build Signals
Build coverage requires EP93xx platform headers and clock/DMA APIs. Runtime signals include successful mode log, correct clock changes for requested pixclock, working LUT updates in 8bpp, blank/unblank behavior, and successful framebuffer mmap.
