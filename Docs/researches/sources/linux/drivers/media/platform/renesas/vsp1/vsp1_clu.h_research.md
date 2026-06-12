# Research: sources/linux/drivers/media/platform/renesas/vsp1/vsp1_clu.h

## Purpose
This header declares the VSP1 Cubic Look-Up Table entity state and creation API. It exposes pad indexes and the type-cast helper used by the CLU implementation.

## Important APIs/data structures
- `CLU_PAD_SINK` and `CLU_PAD_SOURCE` identify the two CLU pads.
- `struct vsp1_clu` embeds the common entity, V4L2 controls, stream-mode cache, spinlock, selected mode, pending table body, and body pool.
- `to_clu()` converts from subdev to CLU object.
- `vsp1_clu_create()` constructs and initializes the entity.

## Control flow
There is no executable flow in the header. The CLU implementation updates the table and mode fields from controls and consumes them during entity frame configuration.

## Dependencies
It includes spinlocks, media entity, V4L2 controls/subdev, and `vsp1_entity.h`; it forward-declares VSP1 device and display-list body types.

## Integration points
The header connects driver entity creation, CLU implementation callbacks, display-list table upload ownership, and V4L2 subdevice control handling.

## Risks
The pending `clu` body is protected by a spinlock and has display-list reference ownership rules. Callers should not manipulate it outside the implementation.

## Test/build signals
Compile signals include successful use of `struct vsp1_clu` in `vsp1_clu.c`. Runtime signals include CLU pad registration, control handler setup, and table body pool destruction during entity teardown.
