# Research: sources/linux/drivers/media/mc/mc-entity.c

## Purpose
This file implements media graph objects, entity pads, graph traversal, pipeline start/stop validation, data/interface/ancillary link management, and helper functions for finding remote pads or firmware-node pads.

## Important APIs/Data Structures
- `media_gobj_create()` and `media_gobj_destroy()` assign graph IDs and maintain media-device lists for entities, pads, links, and interfaces.
- `media_entity_pads_init()` initializes pad arrays and validates sink/source flags.
- `struct media_graph` and graph-walk helpers perform enabled-link depth-first traversal.
- `struct media_pipeline` plus pipeline-walk helpers collect reachable pads, validate enabled links, and mark pads as busy.
- Link APIs include `media_create_pad_link()`, `media_create_pad_links()`, `media_entity_setup_link()`, interface link helpers, and `media_create_ancillary_link()`.

## Control Flow
Entity pad initialization assigns pad ownership/indexes and creates graph objects if the entity is already registered. Graph walks start from an entity, follow enabled data links, skip already-seen entities, and return entities depth-first. Pipeline start populates the reachable pad set from an origin pad, checks each pad is not already in another pipeline, validates enabled sink links through entity ops, enforces `MEDIA_PAD_FL_MUST_CONNECT`, assigns the pipeline pointer to pads, and increments `start_count`. Pipeline stop decrements the count, clears pad pipeline pointers when the final user stops, and optionally frees an allocated pipeline. Link setup validates immutable/nonmodifiable flags, blocks non-dynamic changes on streaming pads, notifies the media device and both entities, then mirrors flags to the backlink.

## Dependencies
- Media device core lists and graph mutex.
- Media entity operations such as `has_pad_interdep`, `link_validate`, `link_setup`, and `get_fwnode_pad`.
- Linux bitmap, list, property/fwnode parsing, allocation, and exported symbol infrastructure.

## Integration Points
- Camera, codec, DVB, and V4L2 drivers use these helpers to build topology exposed by `/dev/media*`.
- Pipeline helpers are used by drivers to lock active graph paths while streaming.
- Link helpers connect source/sink pads, device-node interfaces, and ancillary entities in the media graph.
- Firmware-node pad lookup lets graph parsing connect endpoints to driver pad indexes.

## Risks
- Graph and pipeline operations assume `graph_mutex` is held on many internal paths; lock misuse can corrupt topology or race streaming state.
- Pipeline traversal depends on `has_pad_interdep`; missing entity callbacks default all sink/source pads to interdependent.
- Link flag validation must preserve immutable and non-link-type bits or userspace can change topology in unsupported ways.
- The DFS stack and pipeline walk have explicit depth/size limits, so pathological graphs can hit warnings or `-E2BIG`.

## Test/Build Signals
- Build as part of the media-controller core with exported symbol users across V4L2 and DVB.
- Tests should create entities with valid/invalid pads, create and remove links, change enabled flags, validate immutable/dynamic behavior, and start/stop pipelines with active links.
- Topology tests should verify graph object IDs, topology version increments, interface links, ancillary links, and remote-pad helper return values including `-ENOLINK` and `-ENOTUNIQ`.
