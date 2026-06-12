# Research: sources/linux/drivers/media/platform/sunxi/sun6i-mipi-csi2/sun6i_mipi_csi2.c

## Purpose
This file implements the Allwinner A31 MIPI CSI-2 receiver as a V4L2 bridge subdevice. It binds to a sensor, configures the CSI-2 controller and external D-PHY, and forwards streams downstream through its source pad.

## Important APIs/Data Structures
Important data includes `sun6i_mipi_csi2_formats`, which maps Bayer media-bus codes to MIPI CSI-2 data types and bits per pixel. Important APIs include V4L2 subdev pad/video ops, async subdev notifier, media pad links, `phy_mipi_dphy_get_default_config`, generic PHY reset/configure/power, regmap MMIO, clocks, resets, and runtime PM.

## Control Flow
Probe sets up resources, initializes the D-PHY, enables runtime PM, and registers the bridge subdev. The bridge parser reads endpoint 0 as `V4L2_MBUS_CSI2_DPHY`, optionally registers a notifier if a sensor exists, and registers the subdev asynchronously. Stream-on resumes PM, reads sensor `V4L2_CID_PIXEL_RATE`, computes D-PHY timings from pixel rate/bpp/lane count, resets/configures the PHY, programs controller reset/unpack/version/channel/lane/data-type registers, powers on the PHY, and starts the source subdev.

## Dependencies
It depends on the external D-PHY named `"dphy"`, a `"mod"` clock, shared reset, a regmap initialized through the `"bus"` clock, a firmware graph endpoint, and a sensor that exposes `V4L2_CID_PIXEL_RATE`.

## Integration Points
The media graph link is remote sensor source to this subdev sink; this subdev's source pad is intended to connect to the CSI capture bridge. The data type selected here must match the downstream CSI bridge/capture media-bus format.

## Risks
Only RAW8 and RAW10 Bayer formats are supported. Missing or zero pixel-rate control prevents streaming. The code comments document a hardware-specific version-enable sequence needed for reliable capture, so reordering register writes is risky. Only virtual channel 0 is configured for active use.

## Test/Build Signals
Runtime signals include successful async binding, immutable media link creation, D-PHY configuration logs, nonzero controller version readback, and successful sensor `s_stream(1)`. Build signals include availability of generic PHY MIPI D-PHY helpers.
