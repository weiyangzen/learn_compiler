# Research: sources/linux/drivers/video/fbdev/omap/lcdc.c

## Purpose
This file implements the OMAP1 internal LCD controller as a legacy `lcd_ctrl`. It allocates framebuffer and palette memory, configures LCDC timing registers, programs LCD DMA, handles LCDC interrupts, supports internal auto-refresh mode, and serves as the internal DMA engine for external controllers.

## Important APIs/Data Structures
The integration object is `const struct lcd_ctrl omap1_int_ctrl`. State lives in `static struct omap_lcd_controller lcdc`, including update mode, external mode, active frame geometry, color mode, palette memory, IRQ mask, completions, LCD clock, framebuffer memory, and an optional DMA callback. Exported symbols `omap_lcdc_set_dma_callback()` and `omap_lcdc_free_dma_callback()` let external interfaces observe LCD DMA completion.

## Control Flow
`omap_lcdc_init()` gets clocks, sets LCD clock rate, requests the LCDC IRQ, reserves LCD DMA, configures single-transfer/external mode, allocates palette RAM for internal mode, and allocates framebuffer memory. `omap_lcdc_setup_plane()` validates the single GFX plane, computes bpp/palette metadata from color mode, and reprograms DMA immediately for external mode or after stopping the controller in auto-update mode. `omap_lcdc_set_update_mode()` in internal mode programs panel timing registers, loads the palette, sets LCD DMA for frame load, and enables the controller; disabling waits for frame completion and stops DMA. The IRQ handler handles DONE, LOADED_PALETTE, FIFO underflow, and sync-lost conditions.

## Dependencies
The file depends on OMAP1 IO helpers, OMAP1 CPU/machine detection, DMA-mapping APIs, common clocks, `omapfb.h`, `lcdc.h`, and `lcd_dma.h`.

## Integration Points
`omapfb_main.c` initializes and calls `omap1_int_ctrl` for normal internal LCD operation. `hwa742.c` uses it in external mode to source window DMA into the external interface. `sossi.c` registers a DMA callback through the exported callback API.

## Risks
The code contains several fatal `BUG()` paths for unsupported modes. Controller disable waits can time out. Palette load and frame DMA sequencing are tightly coupled to interrupts and LCDC status bits. Memory allocation is write-combined DMA memory and assumes a single plane. The source snapshot has duplicated braces/lines in places, which would be a build signal to verify in this training tree.

## Test/Build Signals
Build requires OMAP1 legacy fbdev support and LCD DMA definitions. Runtime signals include `omapfb: LCDC initialized`, successful IRQ and DMA reservation, no repeated reset attempts from FUF/sync-lost, palette load completion, and correct auto-update behavior.
