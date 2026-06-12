# Research: sources/linux/drivers/video/fbdev/hgafb.c

## Purpose
This file implements an fbdev driver for Hercules Graphics Adapter-compatible hardware. It detects legacy HGA memory/I/O ports, switches between text and graphics modes, exposes a 720x348 1 bpp framebuffer, and provides simple software-assisted drawing and panning.

## Important APIs/data structures
- Global `hga_vram`, `hga_vram_len`, `hga_mode`, `hga_type`, and release flags track detected hardware and reserved resources.
- `hga_default_var` and `hga_fix` define the fixed mono framebuffer.
- Low-level helpers write CRTC and mode ports, detect cards, set text/graphics modes, blank output, clear VRAM, and pan by programming start address.
- fbdev callbacks cover open/release, setcolreg, pan_display, blank, fillrect, copyarea, and imageblit.
- `rowaddr()` and `HGA_ROWADDR()` encode the Hercules interleaved scanline memory layout.

## Control flow
Module init registers a platform driver and a simple platform device unless `fb_get_options("hgafb")` disables it. Probe detects the card by reserving 0xb0000 memory, mapping it, reserving I/O ports, testing memory/registers, and checking VSYNC activity. It then allocates `fb_info`, initializes fixed/variable data and callbacks, points `screen_base` at HGA VRAM, registers fbdev, and stores driver data. Opening the fb switches to graphics mode and clears the screen; release restores text mode. Remove restores text mode, unregisters fbdev, unmaps VRAM, and releases I/O regions.

## Dependencies
The driver depends on legacy VGA/HGA I/O ports, platform-device scaffolding, fbdev, MMIO/PIO accessors, spinlocks for register access, and fixed PC memory at 0xb0000.

## Integration points
The platform device and driver are both named `hgafb`. The `nologo` module parameter controls startup logo behavior. fbdev exposes y-pan acceleration flags, custom mono drawing callbacks, and MMIO mmap support.

## Risks
Card detection writes test patterns to legacy video memory and VGA-style registers, so it must only run on compatible systems. Several global state variables mean only one adapter is handled. Drawing helpers assume byte-aligned widths and mono layout. Busy loops on VSYNC/status and direct port I/O are hardware-sensitive.

## Test/build signals
Runtime signals are successful memory and port reservation, HGA type detection log, registered `HGA` framebuffer, graphics mode on open, text mode restoration on release/remove, working y-pan in multiples of eight scanlines, and blank/unblank toggling video enable.
