# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/handles.h

## Purpose
`handles.h` centralizes numeric RM object handles used by Nouveau's GSP-RM object hierarchy.

## Important APIs/Data Structures
Macros define client handles (`NVKM_RM_CLIENT(id)` and mask), device/subdevice/display/VASPACE handles, FIFO channel handles, and graphics object handles.

## Control Flow
There is no executable flow. Allocation code uses the macros when constructing or referencing RM objects.

## Dependencies
The header is self-contained but semantically depends on RM object hierarchy conventions.

## Integration Points
It keeps handle assignment stable across client, device, display, FIFO, and graphics allocation code.

## Risks
Handle collisions corrupt RM object hierarchy. Changing values breaks compatibility with versioned RM RPC payload expectations.

## Test/Build Signals
Runtime signal is successful RM object allocation/free without handle collision or parent/child mismatch errors.
