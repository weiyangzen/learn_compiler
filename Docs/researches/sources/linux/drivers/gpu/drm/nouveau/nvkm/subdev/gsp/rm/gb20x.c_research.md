# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/gb20x.c

## Purpose
`gb20x.c` defines RM class metadata for GB20x devices.

## Important APIs/Data Structures
`gb20x_gpu` lists GB20x display, usermode, FIFO, CE, graphics, video, and OFA classes. It includes the relevant FIFO and CE private headers for class/helper definitions.

## Control Flow
There is no executable flow; other code consumes this table.

## Dependencies
It depends on `gpu.h`, CE/FIFO private helpers, and NVIF class constants.

## Integration Points
GB202-family GSP support points at this metadata for RM-backed object allocation.

## Risks
Incorrect class IDs or unsupported engine entries cause allocation failures on GB20x devices.

## Test/Build Signals
Runtime signal is successful GB20x RM display and engine construction.
