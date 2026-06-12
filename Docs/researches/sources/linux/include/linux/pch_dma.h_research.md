# Research: sources/linux/include/linux/pch_dma.h

## Purpose
Declares platform data for Intel PCH DMA slave channels.

## Important APIs/Data Structures
`enum pch_dma_width` encodes 1-, 2-, and 4-byte transfer widths. `struct pch_dma_slave` contains the DMA device pointer, channel ID, transmit and receive register DMA addresses, and transfer width.

## Control Flow
The header has no executable logic. DMA client drivers populate the descriptor and pass it to DMAengine-aware setup paths.

## Dependencies
Includes `linux/dmaengine.h` for DMAengine types and DMA address definitions.

## Integration Points
Peripheral drivers using PCH DMA channels use this structure to bind their register addresses and channel constraints to the DMAengine provider.

## Risks
Wrong `tx_reg`/`rx_reg`, channel ID, or width settings can cause data corruption or failed DMA transfers. The descriptor lifetime must match the consumer's configuration use.

## Test/Build Signals
Build signals include DMAengine client compilation. Runtime validation should cover successful DMA channel request, correct transfer width programming, and device-specific TX/RX transfers.
