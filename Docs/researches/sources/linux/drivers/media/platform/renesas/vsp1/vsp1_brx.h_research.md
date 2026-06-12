# Research: sources/linux/drivers/media/platform/renesas/vsp1/vsp1_brx.h

## Purpose
This header declares the VSP1 BRU/BRS blend/ROP entity structure and creation API. It is the shared interface for code that creates, configures, or type-casts BRx subdevices.

## Important APIs/data structures
- `BRX_PAD_SINK(n)` maps an input index to the corresponding sink pad.
- `struct vsp1_brx` embeds `struct vsp1_entity`, register base, control handler, input-to-RPF associations, and background color.
- `to_brx()` converts a V4L2 subdev pointer to `struct vsp1_brx`.
- `vsp1_brx_create()` constructs either a BRU or BRS based on `enum vsp1_entity_type`.

## Control flow
The header has no runtime flow. `vsp1_drv.c` calls `vsp1_brx_create()` during feature-gated entity creation, and pipeline code stores RPF ownership in `inputs[]` before BRx display-list configuration.

## Dependencies
It includes media entity, V4L2 controls/subdev, and `vsp1_entity.h`. It forward-declares `struct vsp1_device` and `struct vsp1_rwpf`.

## Integration points
The header connects BRx creation in the driver, BRx ownership and composition in DRM pipelines, and BRx-specific implementation in `vsp1_brx.c`.

## Risks
The `inputs[]` array is sized to `VSP1_MAX_RPF`, while a given BRU/BRS instance may have fewer hardware pads. Callers must use the entity source pad/input count when iterating.

## Test/build signals
Compile signals include BRx users resolving the create function and `to_brx()` helper. Runtime signals include successful BRU/BRS entity registration and correct RPF-to-input associations during display composition.
