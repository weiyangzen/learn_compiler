# Research: sources/linux/drivers/media/platform/renesas/vsp1/vsp1_entity.h

## Purpose
This header defines the common VSP1 entity abstraction used by all hardware blocks in the driver.

## Important APIs/data structures
`enum vsp1_entity_type` identifies all block kinds. `struct vsp1_route` describes hardware routing registers and node values. `struct vsp1_entity_operations` provides callbacks for destroy, stream/frame/partition configuration, max-width reporting, and partition construction. `struct vsp1_entity` embeds routing, formats, pads, link relationships, V4L2 subdev, active state, and locking.

## Control flow
Entity-specific constructors fill type, index, codes, size limits, and operations, then call `vsp1_entity_init()`. Pipeline code later traverses linked entities and invokes the operation callbacks declared here.

## Dependencies
It depends on Linux lists/mutexes and V4L2 subdev definitions. It forward-declares VSP1 device, display-list, pipeline, partition, and rectangle types to reduce include coupling.

## Integration points
All block headers embed `struct vsp1_entity`. `vsp1_drm.c`, `vsp1_drv.c`, and pipeline code use the source/sink/list fields to build and traverse pipelines. Generic pad helpers declared here are reused by most simple entities.

## Risks
Because this structure is central and mutable, inconsistent updates to `pipe`, `sink`, `sources[]`, and `list_pipe` can corrupt pipeline construction. Operations are optional, so callers must check callback availability as the implementation does.

## Test/build signals
Build signals are broad, as every VSP1 entity depends on this header. Runtime signals include stable media graph traversal, correct format propagation, and successful cleanup of active subdev state.
