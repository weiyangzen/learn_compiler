# Research: sources/linux/drivers/video/fbdev/omap/lcd_dma.h

## Purpose
This header declares the OMAP1 LCD DMA register map and helper API consumed by the legacy OMAP framebuffer controller and external-interface code.

## Important APIs/Data Structures
It defines OMAP1510 LCD DMA register addresses, OMAP1610 LCD DMA register addresses, and an enum for LCD DMA block identifiers: B1 top/bottom and B2 top/bottom. The function declarations cover channel reservation, release, setup, enable, stop, external-controller mode, single-transfer mode, B1 source buffer programming, rotation, virtual x resolution, mirroring, and scaling.

## Control Flow
The header has no executable control flow, but it defines the expected sequence for clients: reserve with `omap_request_lcd_dma()`, set mode and source parameters, call `omap_setup_lcd_dma()`, enable or let the LCD controller trigger DMA depending on mode, then stop and free the channel.

## Dependencies
Consumers need OMAP DMA data-type constants for `omap_set_lcd_dma_b1()` and the OMAP1 IO/register environment implemented in `lcd_dma.c`. The register constants are hard-coded physical IO addresses for OMAP1510 and OMAP1610-family LCD DMA blocks.

## Integration Points
`lcdc.c` includes this header to set framebuffer and palette DMA. `sossi.c` includes it to trigger external display transfers. The API is exported from `lcd_dma.c`, so other legacy OMAP display code can call it when built in compatible configurations.

## Risks
Because the header exposes raw transformation controls separately, correctness depends on callers setting a complete and consistent state before setup. Register constants are OMAP1-specific and unsuitable for OMAP2+ paths. The API has no typed framebuffer object, so address and geometry validation is pushed to callers.

## Test/Build Signals
Build signals are compile-time references from `lcdc.c`, `sossi.c`, and any other OMAP1 users. Runtime validation comes through `lcd_dma.c` behavior: successful channel reservation, no unsupported OMAP1510 transformation BUGs, and successful LCD DMA interrupts for external transfers.
