# Research: sources/linux/drivers/media/platform/renesas/vsp1/vsp1_entity.c

## Purpose
This file implements the shared VSP1 entity framework: routing setup, generic subdevice pad handlers, media link bookkeeping, route lookup, subdev initialization, and entity destruction.

## Important APIs/data structures
It implements `vsp1_entity_route_setup()`, `vsp1_entity_configure_stream/frame/partition()`, generic `vsp1_subdev_*` pad operations, `vsp1_entity_link_setup()`, `vsp1_entity_remote_pad()`, `vsp1_entity_init()`, and `vsp1_entity_destroy()`. The static `vsp1_routes[]` maps entity type/index to hardware routing registers and node IDs.

## Control flow
Entity initialization resolves the route entry, allocates pads and source arrays, initializes media entity and V4L2 subdev state, and stores an active state object. Generic set-format validates media-bus codes, clamps dimensions, adjusts colorspace, propagates sink to source, and resets crop/compose rectangles. Link setup enforces one normal sink/source relationship while allowing histogram fan-out. Route setup writes DPR routing entries, including special HGO/HGT sink routing.

## Dependencies
It depends on media entity and V4L2 subdev state APIs, V4L2 control event helpers, display-list writes, pipeline types, and VSP1 register route definitions.

## Integration points
Almost every VSP1 block embeds `struct vsp1_entity` and uses this file for initialization and default pad behavior. `vsp1_drv.c` installs `vsp1_entity_link_setup()` as the media link setup callback.

## Risks
The file uses `__v4l2_subdev_state_alloc()` despite a FIXME noting drivers should not use it. Route-table mistakes can miswire hardware even if media links look correct. Link setup must ignore HGO/HGT fan-out correctly to preserve pipeline traversal.

## Test/build signals
Signals include successful subdev registration for all entities, correct media-link enable/disable behavior, valid route register entries in display lists, and no active-state lifetime issues during entity destroy.
