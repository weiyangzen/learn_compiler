# Research: sources/linux/drivers/staging/media/imx/imx-media-of.c

## Purpose

`imx-media-of.c` is the Open Firmware discovery helper for the i.MX media controller. It reads CSI node references from the capture subsystem node and adds enabled CSI fwnodes to the media device's V4L2 async notifier.

## Important APIs and Data Structures

The file exports `imx_media_add_of_subdevs()`. The internal helper `imx_media_of_add_csi()` validates a CSI device node and calls `v4l2_async_nf_add_fwnode()` with `struct v4l2_async_connection`.

## Control Flow

`imx_media_add_of_subdevs()` iterates the parent node's `ports` phandle array with `of_parse_phandle(np, "ports", i)`. For each referenced CSI node, it calls `imx_media_of_add_csi()`, releases the node reference, and continues over unavailable nodes or duplicate notifier entries. Any other error stops discovery and returns the error.

`imx_media_of_add_csi()` rejects disabled nodes with `-ENODEV`. It adds enabled fwnodes to `imxmd->notifier` and treats `-EEXIST` as a debug-level duplicate condition.

## Dependencies

This helper depends on OF platform and graph headers, V4L2 async/fwnode support, media subdevice headers, videobuf2 DMA-contiguous headers included through the local media stack, IPUv3 headers, and `imx-media.h`.

## Integration Points

`imx-media-dev.c` calls this during platform probe before registering the async notifier. The resulting waiting list drives binding of CSI platform subdevices and, through their bound callback, registration of the internal IPU topology.

## Risks

The discovery contract is narrow: the top-level node must provide a `ports` phandle list that points to CSI nodes. Missing, disabled, or incorrectly ordered phandles can produce an empty notifier and cause `imx_media_dev_notifier_register()` to fail with `-ENODEV`. Duplicate CSI references are ignored, which is convenient but can mask device tree mistakes.

## Test and Build Signals

Build signals are the exported symbol and no missing fwnode/OF APIs. Runtime checks should cover a valid `fsl,imx-capture-subsystem` node with multiple `ports`, disabled CSI nodes being skipped, duplicate references being tolerated, and a missing `ports` property producing no async subdevices.
