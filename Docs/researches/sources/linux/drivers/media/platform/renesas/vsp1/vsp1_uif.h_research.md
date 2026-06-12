# Research: sources/linux/drivers/media/platform/renesas/vsp1/vsp1_uif.h

## Purpose
`vsp1_uif.h` declares the User Logic Interface wrapper and APIs for creating UIF entities and retrieving their CRC result.

## Important APIs/Data Structures
Macros define `UIF_PAD_SINK` and `UIF_PAD_SOURCE`. `struct vsp1_uif` embeds `struct vsp1_entity` and `m3w_quirk`, which records whether horizontal register values must be halved for R-Car M3-W. `to_uif()` converts from V4L2 subdev to wrapper. Public functions are `vsp1_uif_create()` and `vsp1_uif_get_crc()`.

## Control Flow
There is no executable flow in the header. Its fields are used by UIF creation, crop/format handling, stream configuration, and CRC readback.

## Dependencies
The header depends on the VSP1 entity abstraction and fixed-width integer types through included kernel headers. It forward-declares the VSP1 device.

## Integration Points
`vsp1_uif.c` implements this interface. Pipeline/entity traversal treats UIF as another VSP1 entity with two pads and stream configuration. External code can use `vsp1_uif_get_crc()` to retrieve the DISCOM CRC after processing.

## Risks
Pad numbering is part of the media graph ABI. The quirk flag is implementation-specific but lives in the shared structure; wrong initialization affects measured crop coordinates.

## Test/Build Signals
Build coverage comes from UIF implementation and VSP1 entity initialization code. Runtime signals include subdev creation, crop selection behavior, and nonzero/stable CRC results for known input regions.
