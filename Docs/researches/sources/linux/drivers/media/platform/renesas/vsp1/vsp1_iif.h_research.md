# Research: sources/linux/drivers/media/platform/renesas/vsp1/vsp1_iif.h

## Purpose
This header declares the VSP1/VSPX IIF ISP Interface entity state, pad indexes, cast helper, and creation API.

## Important APIs/data structures
- `VSPX_IIF_SINK_PAD_IMG` and `VSPX_IIF_SINK_PAD_CONFIG` name the image and configuration sink pads used by VSPX flows.
- `struct vsp1_iif` embeds the common VSP1 entity.
- `to_iif()` converts from V4L2 subdev to IIF object.
- `vsp1_iif_create()` creates the entity.

## Control flow
The header has no executable flow. VSPX-capable device creation calls the create function, and pipeline code uses the pad constants to connect image/config streams.

## Dependencies
It includes V4L2 subdev and `vsp1_entity.h`.

## Integration points
The header links IIF implementation, top-level feature-gated creation, and VSPX/ISP integration code.

## Risks
The pad numbering has a gap between image pad 0 and config pad 2, matching hardware/media-graph expectations. Callers must not assume sink pads are contiguous by semantic role.

## Test/build signals
Compile signals include IIF implementation and VSPX code resolving this interface. Runtime signals include correct media pad layout for VSPX pipelines.
