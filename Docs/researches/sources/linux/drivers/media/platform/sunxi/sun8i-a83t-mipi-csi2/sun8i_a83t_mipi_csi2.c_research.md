# Research: sources/linux/drivers/media/platform/sunxi/sun8i-a83t-mipi-csi2/sun8i_a83t_mipi_csi2.c

## Purpose
This file implements the Allwinner A83T MIPI CSI-2 receiver bridge and coordinates its integrated D-PHY, clocks, reset, media subdevice, async sensor binding, and runtime PM.

## Important APIs/Data Structures
Important format data maps RAW8/RAW10 Bayer media-bus codes to MIPI CSI-2 data types and bits per pixel. APIs include V4L2 subdev pad/video ops, async notifier binding, media pad links, generic PHY D-PHY configuration, regmap MMIO, runtime PM, clock/reset APIs, and platform driver registration.

## Control Flow
Probe acquires regmap, `mod`, `mipi`, and `misc` clocks, reset, registers the integrated D-PHY, enables runtime PM, and sets up the bridge subdev. Runtime resume enables clocks, deasserts reset, and writes required controller/DPHY initialization values. Stream-on checks for a bound source subdev, resumes PM, reads sensor pixel rate, computes D-PHY timing, resets/configures the PHY, programs CSI-2 reset/config/lane/data-type registers, enables sync, powers on the PHY, and starts the source.

## Dependencies
It depends on the integrated D-PHY registration helper, A83T register macros, sensor `V4L2_CID_PIXEL_RATE`, firmware graph endpoint 0 as CSI-2 D-PHY, and downstream media graph links.

## Integration Points
The media graph links the sensor to this bridge's sink and exposes a source pad for downstream CSI capture. The integrated D-PHY uses the same device/regmap and is controlled through generic PHY calls from this receiver.

## Risks
The controller initialization writes several magic "hardware lock" values; skipping or reordering them can cause unsolicited interrupts or failed capture. Only virtual channel 0 is actively configured. Only RAW Bayer formats are supported. Cleanup calls `phy_exit` even though the PHY is created as a provider rather than initialized through `phy_init` in this file, so PHY lifecycle assumptions matter.

## Test/Build Signals
Runtime signals include async sensor binding, media link creation, runtime resume writing init values, version readback, D-PHY power-on, and successful upstream `s_stream`. Build signals include successful linkage with `sun8i_a83t_dphy.o`.
