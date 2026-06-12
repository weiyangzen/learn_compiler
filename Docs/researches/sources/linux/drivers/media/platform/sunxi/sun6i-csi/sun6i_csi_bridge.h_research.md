# Research: sources/linux/drivers/media/platform/sunxi/sun6i-csi/sun6i_csi_bridge.h

## Purpose
This header declares the sun6i CSI bridge subdevice state, supported input format metadata, async source state, and bridge helper APIs.

## Important APIs/Data Structures
Important definitions include bridge pad indexes, `struct sun6i_csi_bridge_format`, `struct sun6i_csi_bridge_source`, `struct sun6i_csi_bridge_async_subdev`, and `struct sun6i_csi_bridge`. Exported helpers report bridge dimensions and format, find format descriptors, and set up/clean up the bridge.

## Control Flow
The header has no runtime control flow, but it defines the calls used by core probe and capture validation. Bridge setup is called from `sun6i_csi.c`; capture asks bridge helpers for dimensions/media-bus code during validation and configuration.

## Dependencies
It depends on V4L2 device and fwnode endpoint types. The bridge state embeds a V4L2 subdev, async notifier, media pads, media-bus format, mutex, and two possible source endpoints.

## Integration Points
The bridge header is the contract between the core platform file, input-source binding, and the capture video node. It also exposes endpoint source metadata used for parallel versus MIPI hardware configuration.

## Risks
Consumers assume `mbus_format` is protected by `bridge.lock`. The source bookkeeping assumes at most one parallel and one MIPI source endpoint by fixed port IDs.

## Test/Build Signals
Build signals are prototype consistency across bridge, capture, and core files. Runtime signals are correct source expectation flags and stable pad format state under concurrent media-ctl operations.
