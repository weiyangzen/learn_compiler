# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/wimm.h

## Purpose
`wimm.h` declares the window immediate-channel initialization interface for unified window planes.

## Important APIs/data structures
It declares `nv50_wimm_init()` for class selection and `wimmc37b_init()` for the concrete implementation. Both work with `struct nouveau_drm`, a class ID, and `struct nv50_wndw`.

## Control flow
The header contains no runtime flow. It defines the initializer signatures consumed by `wndw.c` and `wimm.c`.

## Dependencies
It includes `wndw.h`, which provides the `nv50_wndw` structure and immediate callback types.

## Integration points
Used when `nv50_wndw_new()` creates GV100+ primary/overlay windows. The concrete initializer stores `wndw->immd`, which generic atomic commit uses for point updates.

## Risks
Prototype changes affect both the class selector and concrete initializer. If initialization does not set `wndw->interlock.wimm`, immediate updates may not be interlocked correctly.

## Test/build signals
Compile coverage is the primary signal. Runtime signals come from point-only plane movement working without full window-channel updates.
