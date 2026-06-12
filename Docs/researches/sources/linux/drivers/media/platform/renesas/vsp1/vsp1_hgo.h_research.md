# Research: sources/linux/drivers/media/platform/renesas/vsp1/vsp1_hgo.h

## Purpose
This header declares the VSP1 HGO one-dimensional histogram entity and its frame-end readout API.

## Important APIs/data structures
- `struct vsp1_hgo` embeds `struct vsp1_histogram`, control handler storage, selected `max_rgb` state, and selected `num_bins`.
- `to_hgo()` converts a V4L2 subdev pointer to the HGO object.
- `vsp1_hgo_create()` constructs the entity and metadata video node.
- `vsp1_hgo_frame_end()` reads and completes histogram data at frame end.

## Control flow
The header has no executable flow. The driver creates HGO during entity setup, and pipeline frame-end code calls the declared readout function when the HGO entity participates in a pipeline.

## Dependencies
It includes media entity, V4L2 controls/subdev, and `vsp1_histo.h`, which supplies the shared histogram abstraction.

## Integration points
This header links top-level entity creation, histogram framework, and frame-end interrupt handling for HGO.

## Risks
The selected metadata layout is stored in the HGO instance and must stay synchronized with controls applied at stream configuration time.

## Test/build signals
Compile signals include `vsp1_drv.c` and HGO implementation resolving the create/readout declarations. Runtime signals include HGO control registration and frame-end metadata buffer completion.
