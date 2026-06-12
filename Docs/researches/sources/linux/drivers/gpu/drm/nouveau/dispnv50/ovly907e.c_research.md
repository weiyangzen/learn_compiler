# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/ovly907e.c

## Purpose
`ovly907e.c` implements GF110-era overlay image programming and publishes a reusable overlay function table for 907E-compatible and 917E-compatible overlays.

## Important APIs/data structures
It exports `const struct nv50_wndw_func ovly907e` and `ovly907e_new()`. The private format list adds floating-point XBGR16161616F support to earlier YUV, XRGB, XRGB1555, and XBGR2101010 formats.

## Control flow
The image setter emits NV907E methods for present control, context DMA, opaque composition, offset, size, storage, and params. The function table reuses baseline acquire/release/scale/update helpers and 827E notifier handling.

## Dependencies
It depends on `ovly.h`, `atom.h`, NVIF push helpers, and `cl907e` register definitions.

## Integration points
`nv50_ovly_new()` selects `ovly907e_new()` for GF110 overlay control DMA classes. `ovly917e.c` reuses the exported `ovly907e` function table with a different format list.

## Risks
Composition mode changes from older opaque-suspend-base to opaque, affecting how overlay interacts with base. Format additions require matching image format conversion in generic window atomic acquire.

## Test/build signals
Build validates the exported function table and NV907E method names. Runtime signals include GF110 overlay scanout, 16-bit floating overlay format operation, and notifier completion.
