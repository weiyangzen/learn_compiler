# Research: sources/linux/include/media/media-entity.h

## Purpose
Defines the Media Controller graph model: graph objects, entities, pads, links, interfaces, pipelines, graph walks, link setup, and topology helper APIs.

## Important APIs/Data Structures
- enum media_gobj_type, struct media_gobj, and ID helpers encode typed graph object IDs.
- struct media_entity, media_pad, media_link, media_interface, and media_intf_devnode represent graph nodes, endpoints, edges, and device-node interfaces.
- struct media_entity_operations provides get_fwnode_pad, link_setup, link_validate, and has_pad_interdep callbacks.
- Entity enum and graph structs support visited-bitmaps and deprecated graph walking.
- Pipeline structs and APIs media_pipeline_start/stop/alloc_start and iterators track streaming pads/entities.
- Link APIs create/setup/remove pad and interface links and find remote pads.
- Conversion macros map graph objects back to container structs.

## Control Flow
Drivers initialize pads/entities, register entities with a media_device, create pad or interface links, and use media_entity_setup_link() to change enabled state. Starting a pipeline walks enabled links, validates links through entity ops, assigns a media_pipeline to pads, and later stop tears that association down.

## Dependencies
- linux bitmap/bug/container_of/fwnode/list/media/minmax/types
- UAPI media flags such as MEDIA_PAD_FL_* and MEDIA_LNK_FL_*.
- media_device is forward-referenced and supplied by media-device.h users.

## Integration Points
- Core topology layer used by V4L2 subdevices, video devices, DVB, and other media components.
- Fwnode pad resolution integrates firmware graph endpoints with media pads.
- Interface links bind entities to character device interfaces.

## Risks
- Callbacks are documented as called with graph_mutex held; implementations must avoid lock inversions.
- media_entity_cleanup is a stub when MEDIA_CONTROLLER is enabled and a do-nothing macro otherwise, so pad/link ownership must be understood.
- Unique remote-pad helpers return ERR_PTR values, not NULL, for no-link or non-unique cases.
- Deprecated graph-walk APIs still require graph_mutex and cleanup.

## Test/Build Signals
Build media-controller users. Runtime signals include correct topology enumeration, link enable/disable validation, pipeline start/stop nesting, unique remote-pad error handling, and no leaks when entities/interfaces are removed.
