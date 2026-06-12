# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/ad10x.c

## Purpose
`ad10x.c` defines RM class metadata for Ada AD10x devices.

## Important APIs/Data Structures
`ad10x_gpu` lists AD102 display root/core classes, Ampere-style usermode/FIFO classes, Ada graphics classes, and video/OFA class IDs.

## Control Flow
There is no executable flow; it is a static capability table.

## Dependencies
It depends on `gpu.h`, FIFO private helpers, and NVIF class definitions.

## Integration Points
AD102 GSP support points at this table so RM-backed display and engine objects use Ada class IDs.

## Risks
Mixing Ampere and Ada class IDs is intentional here but sensitive; wrong values can fail only on specific engine creation paths.

## Test/Build Signals
Runtime signal is successful AD10x RM object allocation for display, FIFO, GR, CE, and video engines.
