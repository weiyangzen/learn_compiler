# Research: sources/linux/include/dt-bindings/dma/xlnx-zynqmp-dpdma.h

## Purpose
Defines channel IDs for the Xilinx ZynqMP DisplayPort DMA (DPDMA) binding. The constants identify video, graphics, and audio DMA channels.

## Important APIs/Data Structures
Exports `ZYNQMP_DPDMA_VIDEO0`, `ZYNQMP_DPDMA_VIDEO1`, `ZYNQMP_DPDMA_VIDEO2`, `ZYNQMP_DPDMA_GRAPHICS`, `ZYNQMP_DPDMA_AUDIO0`, and `ZYNQMP_DPDMA_AUDIO1`.

## Control Flow
There is no executable flow. DTS or driver-facing channel specifiers use these IDs, and the DPDMA provider selects the corresponding hardware channel.

## Dependencies
No includes. It depends on the ZynqMP DPDMA driver using the same channel ordering.

## Integration Points
Used by display pipeline device-tree nodes to bind planes and audio streams to DPDMA channels.

## Risks
Video and graphics channels are distinct even though they are all display DMA paths. A wrong ID can bind a plane or audio stream to the wrong channel and fail only at display/audio runtime.

## Test/Build Signals
Build signals are DTS preprocessing success. Runtime signals are correct plane scanout and audio DMA operation through the requested channel IDs.
