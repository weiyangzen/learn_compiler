# Research: sources/linux/include/linux/mtd/lpc32xx_mlc.h

## Purpose
Provides platform data for the LPC32xx MLC NAND controller.

## Important APIs/data structures
`struct lpc32xx_mlc_platform_data` contains a `dma_filter_fn` used to select DMA channels for the controller.

Local declaration scan: 1 macros, 1 struct declarations, 0 enum declarations. Notable declarations include structs `lpc32xx_mlc_platform_data`.

## Control flow
Board/platform setup supplies the platform data; the controller driver reads the DMA filter during probe and uses it when requesting DMA resources.

## Dependencies
Includes `linux/dmaengine.h` for `dma_filter_fn`. Direct include scan: `<linux/dmaengine.h>`.

## Integration points
Integrates older non-devicetree LPC32xx board files with the MLC NAND controller driver and the DMA engine.

## Risks
An incorrect DMA filter can bind the wrong channel or fall back to slower/nonfunctional transfers. The header intentionally carries only legacy platform data, so newer DT paths may not use it.

## Test/build signals
Build signals are LPC32xx MLC controller and board-file compilation. Runtime signals include successful DMA channel acquisition and stable NAND transfers.
