# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/gb10x.c

## Purpose
`gb10x.c` defines RM class metadata for GB10x devices.

## Important APIs/Data Structures
`gb10x_gpu` supplies display, usermode, FIFO, CE, graphics, and video/OFA class IDs for GB100/GB102-style GPUs.

## Control Flow
There is no executable flow. The table is static metadata.

## Dependencies
It depends on `gpu.h`, FIFO private helpers, and NVIF class constants.

## Integration Points
GB100 GSP support references this table when constructing RM-backed engines and display.

## Risks
Class metadata must match R570 firmware expectations for GB10x; mismatches appear as allocation failures.

## Test/Build Signals
Runtime signal is successful GB10x RM object allocation.
