# Research: sources/linux/drivers/video/fbdev/xilinxfb.c

## Purpose
This file implements an fbdev driver for Xilinx TFT LCD controller cores. The hardware is fixed-format: 640x480-style truecolor by default, 32 bits per pixel in memory, and a simple register interface for framebuffer base and display control.

## Important APIs/Data Structures
`struct xilinxfb_platform_data` carries resolution, virtual resolution, physical size, rotation, and optional fixed framebuffer physical address. `struct xilinxfb_drvdata` embeds `fb_info`, register mapping or DCR host, framebuffer memory, access flags, control defaults, and pseudo palette. `xilinxfb_ops` supplies mmap/read/write defaults, `fb_setcolreg`, and `fb_blank`. OF compatible strings cover several Xilinx XPS/PLB TFT and DVI controller variants.

## Control Flow
OF probe copies default platform data, allocates driver data, determines BUS versus DCR access from `xlnx,dcr-splb-slave-if`, maps DCR if needed, reads optional `phys-size`, `resolution`, `virtual-resolution`, and `rotate-display`, stores driver data, then calls `xilinxfb_assign()`. Assignment maps BUS registers when applicable, allocates or ioremaps framebuffer memory, clears it, writes the framebuffer address register, detects little-endian register access if readback does not match, enables the display with optional rotation, fills fb fix/var structures, allocates the cmap, and registers the framebuffer. Blank toggles the control register between default enable flags and zero. Remove releases the framebuffer, cmap, DMA/ioremap memory, display enable, and DCR mapping.

## Dependencies
The driver uses platform devices, OF properties, fbdev core, coherent DMA allocation, MMIO accessors, and optionally PowerPC DCR access when `CONFIG_PPC_DCR` is enabled.

## Integration Points
It is an OF platform driver for Xilinx soft IP and exposes a standard truecolor fbdev interface. Hardware access is abstracted through `xilinx_fb_out32()`/`xilinx_fb_in32()` to support BUS, endian variants, and DCR.

## Risks
The controller has no mode-setting flexibility beyond configured properties; bad devicetree dimensions can produce incorrect memory sizing. If fixed `fb_phys` memory is supplied, ownership and lifetime are external. Endianness is inferred through framebuffer-address readback, which assumes the register is readable and stable.

## Test/Build Signals
Build signals include `module_platform_driver`, OF match table, and optional DCR blocks. Runtime validation is successful probe, framebuffer allocation or mapping, register readback, `register_framebuffer()`, palette updates, blank/unblank, and correct display at the configured resolution.
