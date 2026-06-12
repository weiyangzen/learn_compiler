# Research: sources/linux/drivers/video/fbdev/vt8500lcdfb.h

## Purpose
`vt8500lcdfb.h` defines the private state and supported bpp lookup table for the VT8500 LCD framebuffer driver.

## Important APIs/Data Structures
`struct vt8500lcd_info` embeds `struct fb_info` and stores LCD MMIO base, palette CPU pointer, palette DMA address, palette size, and a wait queue used by vsync waits. `bpp_values[]` maps fb bpp values to the controller register encoding used by `vt8500lcd_set_par()`.

## Control Flow
The header has no executable flow, but `to_vt8500lcd_info()` in the C file relies on `struct fb_info` being the first member so `container_of()` can recover private state from fbdev callbacks.

## Dependencies
It assumes Linux fbdev, MMIO, DMA address, size, and wait-queue types are already included by the C file.

## Integration Points
`vt8500lcdfb.c` includes this header and uses both the state struct and bpp table in probe, color, IRQ, ioctl, pan, blank, and remove paths.

## Risks
`bpp_values[]` is defined in a header as a non-const static array, which is acceptable for a single C user but would create per-translation-unit copies if included elsewhere. Reordering `struct vt8500lcd_info` would break `container_of()` assumptions.

## Test/Build Signals
Build verifies all private fields are available to the C file. Runtime bpp testing should ensure every value in `bpp_values[]` maps to the intended LCD controller register mode.
