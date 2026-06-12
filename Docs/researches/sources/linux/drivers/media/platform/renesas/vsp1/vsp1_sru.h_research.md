# Research: sources/linux/drivers/media/platform/renesas/vsp1/vsp1_sru.h

## Purpose
`vsp1_sru.h` declares the Super Resolution Unit entity wrapper and its creation API.

## Important APIs/Data Structures
The header defines `SRU_PAD_SINK` and `SRU_PAD_SOURCE`. `struct vsp1_sru` embeds `struct vsp1_entity`, a V4L2 control handler, and the selected `intensity` value. `to_sru()` converts a V4L2 subdev pointer back to the SRU wrapper. `vsp1_sru_create()` constructs and initializes the entity.

## Control Flow
The header itself has no executable flow. Its structure supports V4L2 control updates in `vsp1_sru.c`, stream configuration through entity operations, and source/sink format propagation through the subdevice state.

## Dependencies
It depends on V4L2 control/subdev declarations and the generic VSP1 entity model. It forward-declares `struct vsp1_device` so creation can be declared without including the full device header.

## Integration Points
`vsp1_sru.c` is the direct implementation. Pipeline construction code can identify the entity as a scaler through `struct vsp1_entity`. Partition setup in video code relies on the entity operations installed during creation.

## Risks
The `intensity` field must stay synchronized with the custom V4L2 control range. Any change to pad numbering would break media graph format routing and userspace assumptions.

## Test/Build Signals
Compile coverage comes from SRU implementation and any VSP1 initialization code that calls `vsp1_sru_create()`. Runtime signals include valid SRU subdev registration, working sink/source pad formats, and accepted intensity control writes.
