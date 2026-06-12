# Research: sources/linux/drivers/gpu/drm/sprd/sprd_drm.h

## Purpose
Declares the minimal shared master-driver types and component platform-driver externs for the Unisoc DRM module.

## Important APIs/data structures
Defines `struct sprd_drm` embedding `struct drm_device` and declares `sprd_dpu_driver` and `sprd_dsi_driver`.

## Control flow
`sprd_drm.c` includes this header to allocate the master object and register all platform drivers in a single array. Component source files provide the extern driver definitions.

## Dependencies
Includes DRM atomic and print headers.

## Integration points
This header links the master, DPU, and DSI compilation units without exposing larger private implementation details.

## Risks
The header is intentionally small; adding shared state here would broaden coupling. Extern driver names must stay synchronized with the definitions in DPU and DSI files.

## Test/build signals
Compile/link coverage occurs when `sprd-drm.o` is linked from all component objects.
