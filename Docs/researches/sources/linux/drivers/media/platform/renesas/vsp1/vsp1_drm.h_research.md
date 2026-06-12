# Research: sources/linux/drivers/media/platform/renesas/vsp1/vsp1_drm.h

## Purpose
This header declares the internal DRM integration state for VSP1 display pipelines.

## Important APIs/data structures
`struct vsp1_drm_pipeline` embeds a `vsp1_pipeline`, a single partition, output dimensions, BRx release coordination, optional UIF entity, CRC configuration, and DU completion callback data. `struct vsp1_drm` stores the per-LIF pipelines, a mutex for BRx allocation, and cached per-RPF input crop/compose/zpos/color-range state.

## Control flow
The state is initialized by `vsp1_drm_init()`, then updated by DU atomic setup functions. The embedded `vsp1_pipeline` is passed to generic pipeline/display-list/entity code. `to_vsp1_drm_pipeline()` recovers the DRM wrapper from a generic pipeline pointer in callbacks.

## Dependencies
It depends on Linux mutex/wait queues, V4L2 rectangle/color enums, public `<media/vsp1.h>` DU types, and `vsp1_pipe.h`.

## Integration points
`vsp1_drv.c` stores this object at `vsp1->drm`. `vsp1_drm.c` is the only implementation user, while generic pipeline code sees the embedded `pipe`.

## Risks
The structure is shared between DU calls and frame-end callbacks, so state changes require the locking model in `vsp1_drm.c`. `inputs[]` is indexed by RPF index and must stay consistent with `pipe.inputs[]`.

## Test/build signals
Build signals are successful inclusion by `vsp1_drm.c` and `vsp1_drv.c`. Runtime signals are correct per-LIF pipeline setup and no stale BRx release waits.
