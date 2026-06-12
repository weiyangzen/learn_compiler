# Research: sources/linux/include/linux/dma/imx-dma.h

## Purpose
This header defines i.MX DMA and SDMA peripheral metadata used by i.MX DMA engine clients.

## Important APIs/Data Structures
`enum sdma_peripheral_type` lists peripheral scripts/types such as memory, UART, SPDIF, ESAI, SSI, ASRC, SAI, multi-FIFO, and others. `enum imx_dma_prio` defines low, medium, high, and highest channel priorities. `struct imx_dma_data` stores peripheral type, priority, DMA request line, and optional peripheral config. `struct sdma_peripheral_config` carries audio/peripheral-specific parameters.

## Control Flow
Peripheral drivers provide `imx_dma_data` through DMA slave configuration or filter parameters. The SDMA/i.MX DMA engine uses the peripheral type, priority, and DMA request to select scripts and configure channels.

## Dependencies
It depends on DMA engine channel objects and i.MX-specific SDMA implementation conventions.

## Integration Points
This is the contract between i.MX peripheral drivers and the i.MX DMA controller drivers for request-line and script selection.

## Risks
Wrong peripheral type or request ID can select an incompatible SDMA script. Priority misuse can starve lower-priority channels. The helper classifiers for IPU/general-purpose channels depend on controller-specific channel metadata.

## Test/Build Signals
Signals include builds of i.MX peripheral DMA clients, audio and UART DMA transfers, channel priority behavior, and correct SDMA script selection for each configured peripheral type.
