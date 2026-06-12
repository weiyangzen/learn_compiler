# Research: sources/linux/drivers/media/platform/sunxi/sun6i-csi/sun6i_csi_bridge.c

## Purpose
This file implements the sun6i CSI bridge subdevice. It negotiates media-bus formats, binds parallel or MIPI CSI-2 sources, programs CSI input format registers, controls stream enable/disable, and creates media links.

## Important APIs/Data Structures
The main format table maps media-bus codes to CSI input format and YUV sequence fields. Important APIs include V4L2 subdev pad/video ops, async notifier ops, `media_create_pad_link`, `v4l2_fwnode_endpoint_parse`, `regmap_write/update_bits`, and runtime PM.

## Control Flow
Setup initializes the bridge subdev, pads, entity ops, async notifier, and expected sources. Binding creates a source-to-bridge link and, in ISP topology, triggers capture setup through `sun6i_csi_isp_complete`. `s_stream(1)` finds the active remote source, resumes PM, clears interrupts, configures parallel or MIPI input, configures format conversion, configures capture if streaming, enables IRQs and CSI capture, then starts the upstream subdev.

## Dependencies
It depends on `sun6i_csi_reg.h` for hardware fields, `sun6i_csi_capture.c` for capture format and configuration helpers, and firmware graph endpoints for source detection.

## Integration Points
The bridge is the media graph midpoint between sensors/MIPI receivers and the capture video node or ISP. It supplies dimensions and media-bus format to capture link validation and hardware programming.

## Risks
Parallel input configuration relies on endpoint bus width, flags, and bus type being accurate. The code enables parallel by default when both parallel and MIPI sources are expected. The format table contains repeated UYVY entries, so enumeration may expose duplicates.

## Test/Build Signals
Signals include successful subdev node registration, media links from remote source to bridge, valid `media-ctl` pad format changes, and correct hardware register writes when streaming starts.
