# Research: sources/linux/include/dt-bindings/dma/axi-dmac.h

## Purpose
Defines bus type values for the Analog Devices AXI DMAC binding. The constants describe whether a DMA endpoint is AXI memory-mapped, AXI stream, or FIFO based.

## Important APIs/Data Structures
Exports `AXI_DMAC_BUS_TYPE_AXI_MM`, `AXI_DMAC_BUS_TYPE_AXI_STREAM`, and `AXI_DMAC_BUS_TYPE_FIFO`.

## Control Flow
There is no executable flow. Device tree uses one of the constants in endpoint/channel properties, and the AXI DMAC driver chooses transfer setup based on the bus type.

## Dependencies
No includes. It depends on the AXI DMAC binding and driver accepting the same enum values.

## Integration Points
Integrated by AXI DMAC device-tree nodes that describe source and destination buses for memory, streaming, or FIFO-connected peripherals.

## Risks
The values are simple enums, so a wrong but valid value can compile and misconfigure transfer semantics. The header does not validate combinations of source and destination bus types.

## Test/Build Signals
Build signals are DTS preprocessing success. Runtime signals are successful DMA channel initialization and data movement for the selected bus topology.
