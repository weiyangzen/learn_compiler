# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/wimm.c

## Purpose
`wimm.c` selects and initializes window immediate channels for GV100+ unified window planes.

## Important APIs/data structures
The exported API is `nv50_wimm_init()`. Its class table maps GB202, GA102, TU102, and GV100 window immediate DMA classes to `wimmc37b_init()`.

## Control flow
`nv50_wimm_init()` class-matches the display object. If a supported class is found, it dispatches to the concrete initializer; otherwise it logs "No supported window immediate class" and returns the failure code.

## Dependencies
It depends on `wimm.h`, NVIF class matching, `nv50_disp()`, and Nouveau logging.

## Integration points
`nv50_wndw_new()` calls this after creating a GV100+ window so point-only updates can use the immediate channel path in `wndw.c`.

## Risks
Window creation fails if the immediate class is unavailable even after the main window channel is allocated. Class table ordering must stay newest-first for compatible class matching.

## Test/build signals
Build validates class constants and initializer prototype. Runtime signals include successful unified window creation and immediate point updates on GV100+ display classes.
