# Research: sources/linux/drivers/video/fbdev/vt8500lcdfb.c

## Purpose
`vt8500lcdfb.c` is a platform fbdev driver for the VIA/WonderMedia VT8500 LCD controller. It maps LCD registers, allocates DMA framebuffer and palette memory, reads display timing from device tree, programs controller timing, handles palette/color operations, supports panning and vsync waits, and registers a framebuffer.

## Important APIs/Data Structures
Important functions include `vt8500lcd_set_par()`, `vt8500lcd_setcolreg()`, `vt8500lcd_ioctl()`, `vt8500lcd_pan_display()`, `vt8500lcd_blank()`, `vt8500lcd_handle_irq()`, `vt8500lcd_probe()`, and `vt8500lcd_remove()`. `vt8500lcd_ops` wires these into fbdev operations alongside `wmt_ge_*` acceleration helpers.

## Control Flow
Probe allocates `vt8500lcd_info` plus pseudo palette, requests and maps MMIO, reads OF display timings and `bits-per-pixel`, allocates double-height framebuffer DMA memory and a palette buffer, requests IRQ, allocates cmap, converts OF mode to `fb_var_screeninfo`, calls `set_par()`, programs framebuffer/palette physical addresses, registers fbdev, and enables the controller. `set_par()` computes fb color layout/line length, disables the controller, waits for idle, writes horizontal/vertical timing registers, then reenables control bits. Vsync ioctl unmasks EOF interrupt, waits with timeout, then masks it again.

## Dependencies
It depends on Linux fbdev, DMA coherent allocation, platform resources, interrupts, OF display timing, MMIO, and `wmt_ge_rops.h`.

## Integration Points
It binds device-tree compatible `"via,vt8500-fb"` through `module_platform_driver()`. It is separate from the VIA UniChrome `via/` subdirectory driver but shares the fbdev subsystem.

## Risks
Manual resource management mixes devm allocation with explicit MMIO/resource/DMA cleanup. `remove()` does not free framebuffer DMA memory shown allocated in probe. `set_par()` busy-waits on a status bit without timeout.

## Test/Build Signals
Build requires OF display timing and WMT GE ROP helpers. Runtime tests should validate probe/remove, all supported bpp values, palette modes, panning, `FBIO_WAITFORVSYNC` timeout/success, and framebuffer DMA cleanup.
