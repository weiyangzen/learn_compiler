# Research: sources/linux/drivers/media/i2c/adv748x/adv748x-csi2.c

## Purpose
`adv748x-csi2.c` implements the ADV748x TXA/TXB CSI-2 transmitter subdevices. These bridge internal HDMI or AFE sources to external CSI-2 receivers, expose D-PHY bus configuration, propagate media-bus formats, own a pixel-rate control, and register internal source links.

## Important APIs/data structures
`struct adv748x_csi2` contains the transmitter page, port, lane counts, pads, pixel-rate control, current source subdev, and V4L2 subdev. TXA supports `MEDIA_BUS_FMT_UYVY8_1X16` and `MEDIA_BUS_FMT_RGB888_1X24`; TXB supports only UYVY. The exported helpers are `adv748x_csi2_init()`, `adv748x_csi2_cleanup()`, `adv748x_csi2_set_virtual_channel()`, and `adv748x_csi2_set_pixelrate()`.

## Control flow
Initialization skips disabled TX ports, initializes the subdev as `MEDIA_ENT_F_VID_IF_BRIDGE`, installs internal ops, creates sink/source pads, attaches the endpoint fwnode, creates a read-only-style pixel-rate control, finalizes subdev state with the shared mutex, and registers asynchronously.

The internal `registered` hook registers/link-connects the AFE source to TXA/TXB when analog inputs exist, defaults AFE to TXB when TXB is present, and links HDMI to TXA when HDMI input exists. `s_stream()` finds the remote source on the TX sink pad and delegates stream enable/disable to that source subdev.

Format control treats TX as format-transparent: sink format is validated against the TX's supported code list and then copied to the source pad. `get_mbus_config()` reports CSI-2 D-PHY and current active lane count.

## Dependencies
This file depends on shared `adv748x.h`, V4L2 async subdev endpoint APIs, media pad links, V4L2 control APIs, and the core link/power logic in `adv748x-core.c`. Pixel-rate updates are driven by the HDMI and AFE source files.

## Integration points
External integration is through device-tree TXA/TXB endpoints and the media graph. Internal integration links HDMI and AFE source pads to the CSI-2 sink pad. Downstream CSI-2 receiver drivers consume the source pad and use `get_mbus_config()` and `V4L2_CID_PIXEL_RATE`.

## Risks
Streaming fails with `-EPIPE` if no remote source is linked. TXB cannot output HDMI and supports only one data lane; lane parsing/enforcement occurs in the core. Pixel-rate control accepts updates only after controls are initialized. Because the transmitter delegates streaming upstream, source-side failures propagate directly.

## Test/build signals
Build with ADV748x enabled. Runtime tests should inspect media links, verify default HDMI-to-TXA and AFE-to-TXB routes, change links to AFE-to-TXA where valid, confirm bus lane reporting, check format propagation on both pads, and validate that `s_stream()` starts/stops the chosen source and powers the TX through source callbacks.
