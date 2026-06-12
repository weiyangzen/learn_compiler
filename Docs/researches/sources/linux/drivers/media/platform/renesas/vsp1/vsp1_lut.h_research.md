# Research: sources/linux/drivers/media/platform/renesas/vsp1/vsp1_lut.h

## Purpose
This header declares the VSP1 1D LUT entity state and constructor.

## Important APIs/data structures
`struct vsp1_lut` embeds `struct vsp1_entity`, owns a V4L2 control handler, protects pending table updates with a spinlock, and stores a pending display-list body plus its pool. `LUT_PAD_SINK` and `LUT_PAD_SOURCE` define the two-pad layout. `to_lut()` converts from subdev to LUT.

## Control flow
Control handling and frame configuration use `lut->lut` as a pending table handoff. Entity lifecycle uses the embedded `entity` and destroy callback to free the body pool.

## Dependencies
It depends on Linux spinlocks, media entity and V4L2 controls/subdevs, and `vsp1_entity.h`.

## Integration points
`vsp1_drv.c` stores the object in `vsp1->lut`; the generic pipeline calls LUT entity operations through the embedded entity.

## Risks
The pending body pointer must be protected by the spinlock in both producer and consumer paths. The header does not hide internal fields, so local users must maintain the reference-counting protocol.

## Test/build signals
Build signals include consistency with LUT implementation. Runtime signals include stable table updates and cleanup through `vsp1_entity_destroy()`.
