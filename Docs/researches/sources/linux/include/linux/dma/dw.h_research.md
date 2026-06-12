# Research: sources/linux/include/linux/dma/dw.h

## Purpose
This header defines platform glue for Synopsys DesignWare DMA and Intel iDMA32 DMA controller drivers.

## Important APIs/Data Structures
`struct dw_dma_chip` describes the controller device, register base, IRQ, channel count, DMA width, platform data, and private controller pointer. APIs include `dw_dma_probe()`, `dw_dma_remove()`, `idma32_dma_probe()`, and `idma32_dma_remove()`, with `-ENODEV` stubs when support is not built.

## Control Flow
Bus-specific glue allocates/fills `dw_dma_chip`, maps registers, supplies IRQ and pdata, then calls the relevant probe helper. Remove paths call the matching remove helper.

## Dependencies
It depends on devices, I/O memory mapping, IRQ information, DesignWare DMA platform data, and Kconfig-selected driver implementations.

## Integration Points
It separates bus enumeration code from the reusable DesignWare DMA engine core.

## Risks
The chip structure must remain valid for the core driver's lifetime. Register base, IRQ, and channel count mistakes lead to controller misconfiguration.

## Test/Build Signals
Signals include builds with DesignWare/iDMA32 enabled and disabled, probe failure unwind, DMA channel enumeration, interrupt handling, and clean remove.
