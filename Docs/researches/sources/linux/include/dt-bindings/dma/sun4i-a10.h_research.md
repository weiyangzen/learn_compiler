# Research: sources/linux/include/dt-bindings/dma/sun4i-a10.h

## Purpose
Defines DMA channel class IDs for the Allwinner sun4i A10 DMA binding. The constants distinguish normal and dedicated DMA channels.

## Important APIs/Data Structures
Exports `SUN4I_DMA_NORMAL` and `SUN4I_DMA_DEDICATED`.

## Control Flow
There is no executable flow. DTS DMA specifiers select a channel class, and the sun4i DMA provider uses that value when allocating/configuring a channel.

## Dependencies
No includes. It depends on the sun4i A10 DMA binding and driver interpreting the same channel type values.

## Integration Points
Used by Allwinner A10-era peripheral nodes to request the correct DMA channel type from the DMA controller.

## Risks
Choosing the wrong class may compile but fail allocation or use an unsuitable channel for a peripheral. The header does not encode peripheral request numbers, only channel class.

## Test/Build Signals
Build signals are DTS preprocessing success. Runtime signals are successful DMA channel allocation and working peripheral transfers for normal or dedicated paths.
