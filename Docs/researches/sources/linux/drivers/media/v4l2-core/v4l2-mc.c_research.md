# Research: sources/linux/drivers/media/v4l2-core/v4l2-mc.c

## Purpose
This file provides V4L2 helpers for media-controller graph creation, source ownership, firmware-node link creation, and pipeline power management. It bridges V4L2 video/subdevice entities with the generic media graph model.

## Important APIs/Data Structures
The main exported APIs are `v4l2_mc_create_media_graph()`, `v4l_enable_media_source()`, `v4l_disable_media_source()`, `v4l_vb2q_enable_media_source()`, `v4l2_create_fwnode_links_to_pad()`, `v4l2_create_fwnode_links()`, `v4l2_pipeline_pm_get()`, `v4l2_pipeline_pm_put()`, and `v4l2_pipeline_link_notify()`. Important data structures are `struct media_device`, `struct media_entity`, `struct media_pad`, `struct media_link`, `struct video_device`, `struct vb2_queue`, and `struct v4l2_subdev`.

## Control Flow
`v4l2_mc_create_media_graph()` scans all entities in a media device, identifies tuners, IF decoders, analog decoders, I/O nodes, software radio nodes, VBI nodes, connectors, and camera sensors, then creates enabled pad links according to those roles. Webcam-style graphs connect sensors directly to V4L I/O, while analog graphs require a decoder and optionally route tuner output through IF video/audio blocks. Connector links are enabled only for the first connector by clearing flags after the first successful link.

Source ownership helpers lock `mdev->graph_mutex`, call optional `enable_source` or `disable_source` callbacks, and translate enable failures to `-EBUSY`. Fwnode link helpers walk source endpoints, resolve remote endpoints, map endpoints to media pads, skip existing links, and create pad links to a selected sink pad. Pipeline PM helpers count video-node users across a graph walk and call subdevice `core.s_power` when use counts cross zero. `v4l2_pipeline_link_notify()` adjusts power before enabling a link and after disabling a link.

## Dependencies
The file depends on the media controller core, V4L2 file handles, V4L2 subdev calls, and videobuf2 queue ownership. It relies on entity function codes such as `MEDIA_ENT_F_TUNER`, pad signal types such as `PAD_SIGNAL_ANALOG`, fwnode graph helpers, and media graph walking infrastructure.

## Integration Points
Drivers use these helpers during registration to populate media graphs and during open/close or link-change paths to synchronize power and source usage. `v4l_vb2q_enable_media_source()` is a vb2 queue callback-friendly adapter from queue owner to `video_device`.

## Risks
Graph creation is heuristic and assumes specific consumer-device topologies; missing entities or pads produce warnings and `-EINVAL`. Power-management rollback depends on `s_power(0)` not failing. Link notification correctness depends on callers using the media graph mutex conventions. Fwnode links silently skip endpoints that cannot be mapped, which is useful for partial graphs but can hide device-tree mistakes without debug logging enabled.

## Test/Build Signals
Build requires media-controller-enabled V4L2 core compilation. Runtime signals include successful media graph enumeration, expected pad links for webcam and analog-TV layouts, no duplicate fwnode links, correct `-EBUSY` source arbitration, and balanced subdevice `s_power` calls across open, close, and link reconfiguration.
