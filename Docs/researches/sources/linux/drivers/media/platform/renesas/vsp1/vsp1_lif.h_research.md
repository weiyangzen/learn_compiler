# Research: sources/linux/drivers/media/platform/renesas/vsp1/vsp1_lif.h

## Purpose
This header declares the VSP1 LIF LCD Controller Interface entity state, pad indexes, cast helper, and creation API.

## Important APIs/data structures
- `LIF_PAD_SINK` and `LIF_PAD_SOURCE` name the two LIF pads.
- `struct vsp1_lif` embeds the common VSP1 entity.
- `to_lif()` converts from V4L2 subdev to LIF object.
- `vsp1_lif_create()` creates an indexed LIF entity.

## Control flow
The header has no executable flow. DRM-mode initialization creates LIF entities and pipeline setup configures their pad formats before stream configuration.

## Dependencies
It includes media entity, V4L2 subdev, and `vsp1_entity.h`.

## Integration points
The header links LIF implementation, top-level entity creation, and DRM display pipeline setup.

## Risks
LIF is an internal display pipeline entity rather than a userspace-facing block. Callers should preserve the indexed creation model because register offsets depend on entity index.

## Test/build signals
Compile signals include `vsp1_drv.c`, `vsp1_drm.c`, and `vsp1_lif.c` resolving LIF types and helpers. Runtime signals include one LIF entity per display pipeline on supported devices.
