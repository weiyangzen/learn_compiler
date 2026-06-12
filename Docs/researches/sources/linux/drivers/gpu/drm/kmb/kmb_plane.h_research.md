# Research: sources/linux/drivers/gpu/drm/kmb/kmb_plane.h

## Purpose
This header defines KMB display plane identifiers, interrupt group masks, plane-private state, and plane lifecycle prototypes.

## Important APIs/Data Structures
`LCD_INT_VL0`, `LCD_INT_VL1`, `LCD_INT_GL0`, and `LCD_INT_GL1` group DMA done/idle/error bits for the four hardware layers. `enum layer_id` names layers 0-3, while `enum sub_plane_id` names Y/U/V subplanes. `struct kmb_plane` wraps a `drm_plane` and layer id. `struct layer_status` tracks deferred plane disables and associated LCD control bits. `struct disp_cfg` caches initial width, height, and format.

## Control Flow
There is no runtime flow in the header. The C implementation uses these definitions to initialize planes, reject unsupported atomic changes, program DMA registers, and defer layer disable until EOF IRQ handling.

## Dependencies
It depends on DRM plane types and KMB LCD register bit definitions from `kmb_regs.h`.

## Integration Points
`kmb_drv.h` embeds arrays of `struct disp_cfg` and `struct layer_status`. `kmb_plane.c` implements `kmb_plane_init` and `kmb_plane_destroy`; `kmb_drv.c` inspects `plane_status` in LCD IRQ handling.

## Risks
`KMB_MAX_PLANES` is set to 2 although enums and interrupt macros cover four layers; the implementation only iterates initialized planes, so enabling additional layers would require coordinated changes. The duplicate `POSSIBLE_CRTCS` define is harmless but noisy.

## Test/Build Signals
Build signals come from KMB object compilation. Runtime signals are successful primary/overlay plane creation, correct DMA IRQ masks, and clean deferred plane disable on EOF.
