# Research: sources/linux/drivers/media/platform/renesas/vsp1/vsp1_hgt.h

## Purpose
This header declares the VSP1 HGT two-dimensional histogram entity and its frame-end readout API.

## Important APIs/data structures
- `HGT_NUM_HUE_AREAS` defines six configurable hue areas.
- `struct vsp1_hgt` embeds the shared histogram wrapper, control handler, and packed lower/upper hue boundary array.
- `to_hgt()` converts a V4L2 subdev to the HGT object.
- `vsp1_hgt_create()` and `vsp1_hgt_frame_end()` provide lifecycle and readout APIs.

## Control flow
The header has no executable flow. Driver creation allocates HGT through the create API; frame-end handling uses the readout API to produce metadata.

## Dependencies
It includes media entity, V4L2 controls/subdev, and `vsp1_histo.h`.

## Integration points
The header connects HGT implementation, top-level entity creation, shared histogram handling, and pipeline frame-end logic.

## Risks
The hue boundary array stores two values per area and callers must preserve that layout. HGT metadata format is determined by the implementation and shared histogram setup.

## Test/build signals
Compile signals include successful HGT create/readout references. Runtime signals include HGT entity registration and valid hue-area control behavior.
