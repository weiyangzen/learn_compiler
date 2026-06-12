# Research: sources/linux/include/dt-bindings/dma/fsl-edma.h

## Purpose
Defines flag bits for Freescale/NXP eDMA device-tree channel specifiers. The flags describe direction and channel constraints used by eDMA consumers.

## Important APIs/Data Structures
Exports `FSL_EDMA_RX`, `FSL_EDMA_REMOTE`, `FSL_EDMA_MULTI_FIFO`, `FSL_EDMA_EVEN_CH`, and `FSL_EDMA_ODD_CH` as OR-able bit flags.

## Control Flow
No code executes. DTS encodes the requested channel flags, and the eDMA driver interprets them while selecting or configuring a DMA channel.

## Dependencies
No includes. It depends on the eDMA binding and driver using the same flag bits.

## Integration Points
Used by device-tree DMA specifiers for i.MX/Freescale peripherals, especially audio-related remote DMA, FIFO behavior, and even/odd channel restrictions.

## Risks
Flags are independent bits, so invalid combinations can be written unless the driver rejects them. Direction or parity mistakes can produce hard-to-debug DMA channel allocation failures.

## Test/Build Signals
Build signals are DTS preprocessing success. Runtime signals are successful DMA channel allocation and correct RX/TX behavior for peripherals using these flags.
