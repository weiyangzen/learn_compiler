# Research: sources/linux/include/media/v4l2-mc.h

## Purpose
`v4l2-mc.h` declares V4L2 integration helpers for the Media Controller framework. It can create media graphs for common V4L2 hardware, enable or disable exclusive media sources, create fwnode-derived links between subdevices, and manage deprecated pipeline power helpers.

## Important APIs/Data Structures
Under `CONFIG_MEDIA_CONTROLLER`, APIs include `v4l2_mc_create_media_graph()`, `v4l_enable_media_source()`, `v4l_disable_media_source()`, `v4l_vb2q_enable_media_source()`, `v4l2_create_fwnode_links_to_pad()`, `v4l2_create_fwnode_links()`, `v4l2_pipeline_pm_get()`, `v4l2_pipeline_pm_put()`, and `v4l2_pipeline_link_notify()`. When media-controller support is disabled, most helpers become zero-return or no-op inline stubs.

## Control Flow
Graph creation adds links for common PC-consumer V4L2 entities. Source enabling asks media-device source handlers to reserve a source and start a pipeline to the video entity; disabling releases it. Fwnode link creation searches endpoint connections from a source subdevice to a sink pad or sink subdevice and translates them into media links. Deprecated pipeline PM helpers update entity use counts and power state around open/release and link changes.

## Dependencies
The header includes `media/media-device.h`, `media/v4l2-dev.h`, `media/v4l2-subdev.h`, and Linux types. It forward-declares PCI and USB device types to avoid heavier includes.

## Integration Points
It connects `video_device`, `v4l2_subdev`, `media_device`, `media_entity`, `media_pad`, `media_link`, `vb2_queue`, and firmware graph descriptions. It complements `v4l2-fwnode.h` by turning firmware endpoint relationships into media-controller links.

## Risks
`v4l2_mc_create_media_graph()` is meant for simple PC-consumer hardware and is explicitly unsuitable for subdev-centric camera hardware. Fwnode link creation requires sink subdevices to implement `.get_fwnode_pad`; otherwise endpoint ownership cannot be verified. Enabling all created links with `MEDIA_LNK_FL_ENABLED` can be invalid if multiple links are created. Pipeline PM helpers are deprecated and should not be used in new drivers.

## Test/Build Signals
Build should cover media-controller enabled and disabled configurations. Runtime signals include correct media graph link creation, proper exclusive source reservation/release, fwnode links matching firmware endpoints, graceful no-op behavior without media-controller support, and avoidance of deprecated pipeline PM helpers in new code.
