# Research: sources/linux/drivers/media/platform/renesas/vsp1/vsp1_hsit.h

## Purpose
This header declares the VSP1 HSI/HST hue-saturation transform entity state and creation API.

## Important APIs/data structures
- `HSIT_PAD_SINK` and `HSIT_PAD_SOURCE` identify the two pads.
- `struct vsp1_hsit` embeds a common VSP1 entity and an `inverse` direction flag.
- `to_hsit()` converts a V4L2 subdev to `struct vsp1_hsit`.
- `vsp1_hsit_create()` creates either inverse HSI or forward HST.

## Control flow
The header has no executable flow. The create argument determines runtime direction, pad format behavior, and which hardware control register is enabled by the implementation.

## Dependencies
It includes media entity, V4L2 subdev, and `vsp1_entity.h`.

## Integration points
The header is used by top-level VSP1 entity creation and the HSIT implementation. It lets both HSI and HST share one structure and API.

## Risks
The single `inverse` flag encodes entity type, pad formats, and register selection. Any new caller must pass the direction deliberately.

## Test/build signals
Compile signals include `vsp1_drv.c` creating HSI/HST through this API. Runtime signals include registered `hsi` and `hst` entities when `VSP1_HAS_HSIT` is set.
