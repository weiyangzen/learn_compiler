# Research: sources/linux/drivers/video/fbdev/omap/lcdc.h

## Purpose
This header defines the OMAP1 LCD controller register addresses, status bits, control bits, interrupt masks, exported DMA callback helpers, and the `omap1_int_ctrl` controller declaration.

## Important APIs/Data Structures
Important constants include `OMAP_LCDC_BASE`, register offsets for control/timing/status/subpanel/line interrupt/display status, status bits such as DONE, VSYNC, SYNC_LOST, FUF, and LOADED_PALETTE, control bits such as LCD enable and TFT mode, and IRQ mask bits used by `lcdc.c`. The callable API is `omap_lcdc_set_dma_callback()` and `omap_lcdc_free_dma_callback()`.

## Control Flow
The header has no executable flow. It defines the bit-level contract used by `lcdc.c` to enable/disable the controller, program timings, clear status, and manage interrupts. External-interface code can subscribe to LCD DMA completion through the callback functions.

## Dependencies
The file assumes OMAP1 interrupt naming such as `INT_LCD_CTRL` and is meant to be included with `omapfb.h` available for `struct lcd_ctrl`. It is specific to the legacy OMAP1 LCDC hardware block.

## Integration Points
`lcdc.c` is the primary consumer. `lcd_dma.c` reads `OMAP_LCDC_CONTROL` and `OMAP_LCDC_CTRL_LCD_EN` for OMAP1510 running-state detection. `sossi.c` includes this header to register LCDC DMA callbacks through the exported functions.

## Risks
The hard-coded physical register addresses make this unusable for OMAP2+ DSS. Any incorrect bit definition affects interrupt masking or controller reset behavior. The callback API is global and supports only one callback user.

## Test/Build Signals
Compile-time signals are successful inclusion from `lcdc.c`, `lcd_dma.c`, and `sossi.c`. Runtime validation is indirect: LCDC IRQs decode correctly, DMA callbacks fire, and status bits are cleared without interrupt storms.
