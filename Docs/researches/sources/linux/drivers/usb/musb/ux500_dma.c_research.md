# Research: sources/linux/drivers/usb/musb/ux500_dma.c

## Purpose
This file adapts UX500 DMAengine channels to the MUSB DMA controller interface. It allocates fixed TX/RX DMA channels for MUSB endpoints, programs slave scatter-gather transfers to endpoint FIFOs, and reports completion back to the MUSB core.

## Important APIs/Data Structures
`struct ux500_dma_channel` wraps one MUSB `dma_channel` plus its DMAengine channel, endpoint pointer, current length, cookie, direction, and allocation flag. `struct ux500_dma_controller` owns RX and TX channel arrays and the physical MUSB base. Exported APIs are `ux500_dma_controller_create()` and `ux500_dma_controller_destroy()`.

## Control Flow
Controller creation records the MUSB physical resource base, installs MUSB DMA callbacks, requests RX then TX DMAengine channels by name with platform-data fallback filters, and initializes channel state. Allocation maps endpoint numbers 1-8 and 9-15 onto eight channel slots per direction. Programming marks a channel busy, builds a one-entry scatterlist over the DMA address, configures DMA slave source/destination as the endpoint FIFO, submits a slave SG descriptor, and issues it. The callback records actual length, marks the channel free, and calls `musb_dma_completion()`.

## Dependencies
The code depends on DMAengine, platform resource 0 for FIFO physical base, MUSB core DMA abstractions, UX500 channel names, and optional `ux500_musb_board_data` fallback filters from platform data.

## Integration Points
`ux500.c` references these functions through `musb_platform_ops` when `CONFIG_USB_UX500_DMA` is enabled. The adapter relies on MUSB FIFO offsets supplied by the platform I/O helpers and manipulates TX/RX CSR bits during abort.

## Risks
Only aligned buffers, aligned packet sizes, aligned lengths, and transfers at least 512 bytes are considered compatible. Channel mapping is fixed and can reject endpoints outside the supported range. Errors from `dmaengine_slave_config()` are not checked in the configure path.

## Test/Build Signals
Build requires `CONFIG_USB_UX500_DMA` and DMAengine. Runtime signals are successful channel requests, DMA transfer completion callbacks, MUSB DMA completion events, and correct fallback to PIO for incompatible requests.
