# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/ovly.c

## Purpose
`ovly.c` selects the correct legacy overlay DMA-channel implementation for pre-GV100 display classes and wires in the companion overlay immediate channel.

## Important APIs/data structures
The exported API is `nv50_ovly_new()`. Its class table maps overlay DMA classes to `ovly917e_new()`, `ovly907e_new()`, `ovly827e_new()`, or `ovly507e_new()`.

## Control flow
The function class-matches the display object with `nvif_mclass()`, creates the selected overlay window, and then calls `nv50_oimm_init()` so overlay position can be updated through an immediate channel. Any failure returns immediately after logging when no class is supported.

## Dependencies
It depends on `ovly.h`, `oimm.h`, NVIF class matching, `nv50_disp()`, and Nouveau logging.

## Integration points
`head.c` calls `nv50_ovly_new()` when creating legacy heads before GV100. The resulting `nv50_wndw` participates in generic plane atomic check/commit through `wndw.c`.

## Risks
Overlay creation requires both the DMA and immediate channel paths to succeed. Class table ordering matters because newer compatible classes should win before older fallbacks. A failure during immediate initialization leaves the already-created overlay object to be cleaned up through later error handling.

## Test/build signals
Build validates all overlay constructor prototypes and class constants. Runtime signals include overlay plane creation on legacy display classes and no "No supported overlay class" or immediate-class errors.
