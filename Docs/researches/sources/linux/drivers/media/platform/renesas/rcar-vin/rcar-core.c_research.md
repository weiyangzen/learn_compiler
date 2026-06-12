# Research: sources/linux/drivers/media/platform/renesas/rcar-vin/rcar-core.c

## Purpose
This file is the platform, media graph, grouping, routing, controls, and SoC-description core for the Renesas R-Car VIN capture driver. It probes VIN instances, groups related VIN devices into a shared media device, discovers parallel/CSI-2/ISP remotes, creates media links, and selects SoC-specific capabilities.

## Important APIs/data structures
- Global `rvin_group_data`, `rvin_group_lock`, and `rvin_ida` coordinate shared group lifetime and ID allocation.
- `rvin_group_get()`, `rvin_group_put()`, and `rvin_group_init()` create and reference-count a shared `struct rvin_group`.
- `rvin_group_notify_*()` implement async notifier callbacks that bind remotes, register media/video nodes, and tear them down on unbind.
- `rvin_parallel_parse_of()` and `rvin_group_parse_of()` parse fwnode graph endpoints for parallel input, CSI-2 receivers, or ISP blocks.
- `rvin_csi2_link_notify()` validates and programs CSI-2-to-VIN routing through CHSEL on master VINs.
- `rvin_csi2_setup_links()`, `rvin_parallel_setup_links()`, and `rvin_isp_setup_links()` create media graph links.
- `rvin_info` instances and `rvin_of_id_table[]` encode model, max dimensions, NV12/RAW10 support, scaler callbacks, ISP usage, and route tables for each compatible.

## Control flow
Probe allocates `struct rvin_dev`, stores OF match data, maps registers, requests DMA/V4L2 queue setup through `rvin_dma_register()`, gets a VIN id from `renesas,id` or `ida`, initializes the video entity sink pad and alpha control, then selects the pipeline mode. Gen3/Gen4 instances join a CSI-2 or ISP group; older instances join a parallel group. Once all expected VINs in the group have probed, `rvin_group_notifier_init()` registers an async notifier. Completion registers the media device, subdev nodes, all VIN video devices, and then creates links.

CSI-2 link enablement flows through media-device link notification. The code refuses route changes while any entity is streaming, resolves the source remote slot, checks all VINs controlled by the same master use the same CSI-2 receiver, finds the matching route table entry, programs channel routing on the master VIN, and marks the VIN as CSI-backed. Remove disables runtime PM, unregisters video/notifier state when owned by the VIN, releases the group, controls, ids, and DMA registration.

## Dependencies
The file depends on platform-device probing, OF matching, OF/fwnode graph parsing, V4L2 async framework, V4L2 device and control APIs, media controller entities/links/devices, runtime PM, IDA, kref, and helper functions declared in `rcar-vin.h` and implemented in `rcar-dma.c` and `rcar-v4l2.c`.

## Integration points
It integrates with `rcar-dma.c` for queue initialization, stream programming, routing register writes, and alpha changes. It integrates with `rcar-v4l2.c` to register/unregister each video node once the media graph is complete. Upstream integration is via parallel sensors/decoders, R-Car CSI-2 subdevices, or R-Car ISP subdevices described in device tree.

## Risks
Group setup waits for all enabled VIN nodes before registering notifiers, so a missing or misdescribed VIN can delay graph creation. CSI-2 route programming depends on correct `renesas,id` values and route tables. Link changes are blocked during streaming, but stale media links or unexpected remote slots can still return `-EBUSY` or `-ENODEV`. The group is currently represented by a single global pointer, so the design assumes one relevant VIN group per driver instance set.

## Test/build signals
Build signals include successful linkage with `rvin_dma_register()`, `rvin_v4l2_register()`, `rvin_set_channel_routing()`, and scaler helpers. Runtime signals include correct VIN count logging, no duplicate `renesas,id` errors, media device registration, video node registration for all group VINs, successful link creation for parallel/CSI-2/ISP paths, and route changes rejected only when expected.
