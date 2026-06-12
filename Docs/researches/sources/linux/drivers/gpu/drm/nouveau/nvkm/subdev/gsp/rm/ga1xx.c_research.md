# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/ga1xx.c

## Purpose
`ga1xx.c` defines RM class metadata for GA10x/GA1xx devices.

## Important APIs/Data Structures
`ga1xx_gpu` supplies Ampere display classes, usermode class, FIFO GPFIFO class and doorbell helper, copy engine class, graphics classes, and NVDEC/NVENC/OFA classes.

## Control Flow
There is no runtime flow in this file; it is consumed as static metadata.

## Dependencies
It depends on `gpu.h`, FIFO private helpers, and NVIF class constants.

## Integration Points
GA102 GSP uses this table to drive RM engine/display allocation for GA10x devices.

## Risks
Class table drift against firmware expectations produces RM allocation failures.

## Test/Build Signals
Runtime signal is successful object allocation using GA1xx class IDs.
