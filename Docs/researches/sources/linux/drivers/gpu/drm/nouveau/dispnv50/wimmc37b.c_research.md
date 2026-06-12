# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/wimmc37b.c

## Purpose
`wimmc37b.c` implements the C37B-compatible immediate channel used to update unified window positions without a full window-channel image update.

## Important APIs/data structures
It exports `wimmc37b_init()`. The private `wimmc37b` function table supplies `point()` and `update()` callbacks for `struct nv50_wimm_func`.

## Control flow
`wimmc37b_point()` writes the output point from `nv50_wndw_atom.point`. `wimmc37b_update()` emits an update method and optionally interlocks with the main window channel based on the interlock array. Initialization creates a DMAC channel without a sync buffer, records the immediate interlock mask, and assigns callbacks.

## Dependencies
It depends on `wimm.h`, `atom.h`, `wndw.h`, NVIF display channel arguments, `pushc37b`, and `clc37b` definitions.

## Integration points
`nv50_wimm_init()` dispatches here for GV100+ classes. `nv50_wndw_flush_set()` calls `wndw->immd->point()` and `update()` when only point state changes or point state accompanies other window changes.

## Risks
Immediate updates depend on correct interlock bits; missing interlock with the main window can race image updates. The DMAC has no sync context, so completion is controlled through push/update ordering rather than window notifiers.

## Test/build signals
Build validates NVC37B update fields. Runtime signals include moving a plane with only `crtc_x/y` changes without triggering image reprogramming and without visual tearing or timeout.
