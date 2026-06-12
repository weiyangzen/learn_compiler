# Research: sources/linux/drivers/video/fbdev/omap/lcd_dma.c

## Purpose
This file implements the OMAP1 LCD DMA helper layer used by the legacy OMAP framebuffer controller. It abstracts register programming for OMAP1510 and OMAP1610 LCD DMA, including source address, geometry, element size, rotation, mirroring, scaling, single-transfer mode, and interrupt callbacks.

## Important APIs/Data Structures
Public functions include `omap_request_lcd_dma()`, `omap_free_lcd_dma()`, `omap_setup_lcd_dma()`, `omap_enable_lcd_dma()`, `omap_stop_lcd_dma()`, and setters for B1 buffer address, external-controller mode, single-transfer mode, rotation, mirror, virtual x resolution, and scale. State is held in `static struct lcd_dma_info lcd_dma`, with reservation, callback, active flag, source geometry, transformation parameters, and mode flags.

## Control Flow
Clients reserve the channel with `omap_request_lcd_dma()`, configure parameters through setter calls, and call `omap_setup_lcd_dma()`. `set_b1_regs()` computes top and bottom addresses plus element/frame indices based on rotation and mirror, then writes either OMAP1510 or OMAP1610 LCD DMA registers. OMAP1610 paths also configure CSDP, CTRL, CCR, source element count, frame count, and double-indexed addressing when transformations are active. `omap_enable_lcd_dma()` explicitly starts DMA only for OMAP16xx external-controller mode. `lcd_dma_irq_handler()` acknowledges block interrupts, clears active state, and invokes the registered callback.

## Dependencies
The file depends on OMAP1 CPU detection, OMAP1 IO accessors, `lcdc.h` register definitions, `lcd_dma.h` declarations, OMAP DMA data-type constants, and the LCD DMA interrupt `INT_DMA_LCD`.

## Integration Points
`lcdc.c` uses this layer to feed the internal LCD controller and to provide DMA callbacks to SoSSI. `sossi.c` starts/stops LCD DMA for external transfers. The header exposes the API to the rest of the legacy OMAP fbdev stack.

## Risks
Several unsupported states call `BUG()`, especially transformations on OMAP1510 and invalid element sizes. `omap_setup_lcd_dma()` asserts DMA is inactive, so callers must sequence controller disable/stop operations correctly. Address math is sensitive to bpp, virtual stride, scale, and rotation; errors can DMA outside framebuffer memory. Reservation misuse also triggers fatal BUG paths.

## Test/Build Signals
The `arch_initcall()` requests `INT_DMA_LCD` only on OMAP1, returning `-ENODEV` elsewhere. Useful runtime signals are successful IRQ request, lack of spurious IRQ warnings, and correct frame output for rotation/mirror/scale combinations.
