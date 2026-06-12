# Research: sources/linux/drivers/media/platform/renesas/vsp1/vsp1_uds.h

## Purpose
`vsp1_uds.h` declares the Up/Down Scaler entity wrapper and APIs needed by pipeline code to create UDS instances and program propagated alpha.

## Important APIs/Data Structures
The header defines `UDS_PAD_SINK` and `UDS_PAD_SOURCE`. `struct vsp1_uds` embeds `struct vsp1_entity` and the `scale_alpha` boolean, which determines whether alpha is scaled with pixels or supplied as a fixed output value. `to_uds()` converts from subdev to wrapper. Public functions are `vsp1_uds_create()` and `vsp1_uds_set_alpha()`.

## Control Flow
The header has no executable flow. It enables the implementation to expose a scaler entity with two pads and lets pipeline/RPF code set alpha through the exported function when needed.

## Dependencies
It depends on V4L2 subdev declarations and the generic VSP1 entity model. It forward-declares `vsp1_device` and `vsp1_dl_body`.

## Integration Points
`vsp1_uds.c` implements the declared functions. `vsp1_pipe.c` calls `vsp1_uds_set_alpha()` while propagating alpha from RPFs. `vsp1_video.c` updates `scale_alpha` based on upstream topology during pipeline setup.

## Risks
`scale_alpha` is pipeline-derived state stored in the entity. Reusing a UDS across differently configured pipelines must ensure this flag is recalculated before stream configuration. Pad number changes would break media graph ABI.

## Test/Build Signals
Compile coverage comes from UDS implementation plus pipeline users. Runtime signals include valid UDS subdev creation, correct alpha behavior with fixed-alpha and alpha-channel inputs, and correct source/sink pad format negotiation.
