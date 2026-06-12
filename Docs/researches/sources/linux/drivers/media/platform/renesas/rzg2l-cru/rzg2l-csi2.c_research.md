# Research: sources/linux/drivers/media/platform/renesas/rzg2l-cru/rzg2l-csi2.c

## Purpose

`rzg2l-csi2.c` implements the Renesas RZ/G2L-family MIPI CSI-2 receiver subdevice driver. It receives a CSI-2 stream from an upstream sensor, configures D-PHY and link timing, and exposes source/sink pads to the media graph.

## Important APIs/Data Structures

- `struct rzg2l_csi2` stores the subdevice, pads, async notifier, remote source, MMIO base, reset and clock handles, lane count, link speed, and SoC-specific info.
- `struct rzg2l_csi2_info` supplies D-PHY enable/disable callbacks, clock requirements, and size limits for RZ/G2L versus RZ/V2H-style variants.
- `struct rzg2l_csi2_format`, timing tables, and HS-settle tables map media-bus formats and link frequencies to hardware programming values.
- `rzg2l_csi2_subdev_ops`, `rzg2l_csi2_pad_ops`, and `rzg2l_csi2_video_ops` expose format, frame-desc, stream, pre-streamon, and post-streamoff operations.

## Control Flow

Probe allocates state, selects match data, maps registers, acquires resets and clocks, initializes runtime PM, configures the V4L2 subdevice, validates data lanes against hardware capability, parses the upstream endpoint, and registers an async notifier. Binding creates an immutable link from the remote sensor to the CSI-2 sink pad.

Before streaming, `pre_streamon` enables the D-PHY and calculates link speed with `v4l2_get_link_freq()`. `s_stream(1)` resumes runtime PM, enables the CSI-2 link, deasserts reset, and starts the remote source. `s_stream(0)` stops the remote source, disables D-PHY and link reception, and drops the runtime PM reference. Format operations clamp size to SoC limits and propagate sink format to source format.

## Dependencies

The driver depends on V4L2 subdev state APIs, async notifier/fwnode parsing, media-controller links, runtime PM, reset and clock frameworks, MIPI CSI-2 data type helpers, and platform MMIO resources.

## Integration Points

It integrates upstream with camera sensor subdevices and downstream with the CRU core via media links. The CRU IP subdevice calls its `pre_streamon`, `s_stream`, `post_streamoff`, and `get_frame_desc` operations as part of the complete capture pipeline.

## Risks

Link-frequency calculation depends on the remote subdevice advertising usable controls or frame descriptors. D-PHY timing tables must match hardware generation and lane speed. The stream-on order is sensitive: D-PHY, link, reset, and remote source calls must unwind correctly on failure. Lane parsing only accepts 1, 2, or 4 lanes and validates against a hardware register, so device tree errors are caught at probe/runtime.

## Test/Build Signals

Build signals are successful `rzg2l-csi2` module compilation with V4L2 fwnode and subdev APIs. Runtime signals include async sensor binding, media link creation, lane validation success, runtime PM resume/suspend, D-PHY timing programming without `-EINVAL`, successful STREAMON/OFF, and valid frame descriptors passed to the CRU.
