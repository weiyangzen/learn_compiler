# Research: sources/linux/include/linux/mtd/lpc32xx_slc.h

## Purpose
Provides platform data for the LPC32xx SLC NAND controller.

## Important APIs/data structures
`struct lpc32xx_slc_platform_data` contains a `dma_filter_fn` callback for DMA channel filtering.

Local declaration scan: 1 macros, 1 struct declarations, 0 enum declarations. Notable declarations include structs `lpc32xx_slc_platform_data`.

## Control flow
Platform code passes this structure to the SLC NAND driver, which consumes the DMA filter during probe before running NAND scan and registration.

## Dependencies
Includes `linux/dmaengine.h` for the DMA filter callback type. Direct include scan: `<linux/dmaengine.h>`.

## Integration points
Connects legacy LPC32xx board descriptions to the SLC NAND controller and DMA engine used by MTD raw NAND support.

## Risks
DMA filter mismatches can prevent probe or corrupt transfers. Because only a callback is provided, all geometry and timing details must come from other platform or driver sources.

## Test/build signals
Compile signals are LPC32xx SLC NAND builds. Runtime signals include DMA setup success and clean raw NAND read/write/erase tests.
