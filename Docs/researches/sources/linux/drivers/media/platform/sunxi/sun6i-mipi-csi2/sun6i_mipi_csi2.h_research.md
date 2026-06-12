# Research: sources/linux/drivers/media/platform/sunxi/sun6i-mipi-csi2/sun6i_mipi_csi2.h

## Purpose
This header declares the sun6i MIPI CSI-2 receiver's pad indexes, format metadata, bridge state, and device resources.

## Important APIs/Data Structures
Important structures are `struct sun6i_mipi_csi2_format`, `struct sun6i_mipi_csi2_bridge`, and `struct sun6i_mipi_csi2_device`. Pad constants define one sink and one source pad.

## Control Flow
The header does not implement flow, but its structures connect platform probe, bridge setup, async notifier callbacks, pad format operations, and stream control.

## Dependencies
It includes generic PHY, regmap, reset, V4L2 device, and V4L2 fwnode headers. The bridge state embeds a subdev, pads, endpoint, notifier, media-bus format, lock, and source subdev pointer.

## Integration Points
The device struct is the shared object for resource setup and subdev operation callbacks. The endpoint records MIPI lane count used by stream-on D-PHY configuration.

## Risks
`source_subdev` must be set by async binding before streaming. `mbus_format` is protected by `bridge.lock`; callers must preserve this locking model.

## Test/Build Signals
Compilation validates declarations against `sun6i_mipi_csi2.c`. Runtime validation includes correct endpoint parsing and pad format retention.
