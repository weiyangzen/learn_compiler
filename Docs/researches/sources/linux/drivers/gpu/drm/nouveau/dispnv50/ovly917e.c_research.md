# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/ovly917e.c

## Purpose
`ovly917e.c` provides the GK104 overlay constructor variant. It reuses the NV907E function table and only changes the supported format list and interlock layout.

## Important APIs/data structures
The exported API is `ovly917e_new()`. The format list includes YUYV, UYVY, XRGB8888, XRGB1555, XBGR2101010, XRGB2101010, and XBGR16161616F.

## Control flow
Construction calls `ovly507e_new_()` with the shared `ovly907e` function table, the 917E format list, the selected class, and the newer interlock shift. There are no local method emitters.

## Dependencies
It depends on `ovly.h`, which provides the shared constructor and `ovly907e` declaration.

## Integration points
Selected by `nv50_ovly_new()` for GK104 overlay control DMA classes. The generic window path consumes the format list through DRM plane initialization.

## Risks
Because method programming is inherited, any 917E hardware difference not covered by format/interlock changes would be missed. The added XRGB2101010 format must be translated correctly by shared image acquisition.

## Test/build signals
Compile coverage validates the shared constructor call. Runtime signals include GK104 overlay creation, exposure of XRGB2101010, and successful overlay commits through the inherited 907E path.
