# Research: sources/linux/drivers/media/usb/uvc/uvc_entity.c

## Purpose
This file implements media-controller entity registration for UVC video chains. It initializes V4L2 subdev/media entities for UVC units and terminals, creates immutable pad links between them, and cleans up media entities.

## Important APIs/data structures
The main inputs are `struct uvc_video_chain` and `struct uvc_entity`. `uvc_mc_register_entities()` is the public registration entry point, and `uvc_mc_cleanup_entity()` releases media-entity resources. Internally, `uvc_mc_init_entity()` maps UVC entity types to media entity functions and initializes pads, while `uvc_mc_create_links()` creates pad links from source entities to sink entities.

## Control flow
Registration walks every entity in a chain and initializes it. Non-streaming entities become V4L2 subdevs with media pads and a function selected from their UVC type. Streaming terminals use the associated `video_device` media entity when present. After all entities are initialized, the file walks the chain again and creates enabled immutable links for each sink pad by resolving `baSourceID` references through `uvc_entity_by_id()`.

## Dependencies
This file depends on V4L2 subdev and media-controller APIs, UVC entity helper macros from `uvcvideo.h`, and `uvc_entity_by_id()` from `uvc_driver.c`.

## Integration points
`uvc_driver.c` calls media-controller registration when `CONFIG_MEDIA_CONTROLLER` is enabled and calls cleanup from the final device delete path. The entities and pads are allocated during descriptor parsing in `uvc_driver.c`; video device entities are registered by the normal video registration path.

## Risks
Invalid or missing `baSourceID` references cause link creation to fail. Streaming terminals without a registered video device are skipped, so link visibility depends on registration order. Media function mapping is approximate for processing and extension units. Cleanup must mirror initialization for both subdev entities and video-device entities.

## Test/build signals
Build signals require `CONFIG_MEDIA_CONTROLLER=y` and successful inclusion of `uvc_entity.o`. Runtime signals include media graph nodes for camera/processing/selector/extension/connector entities, enabled immutable links matching UVC topology, and clean media graph removal on disconnect.
