# Research: sources/linux/drivers/media/platform/sunxi/sun8i-a83t-mipi-csi2/sun8i_a83t_mipi_csi2.h

## Purpose
This header declares the A83T MIPI CSI-2 receiver pad indexes, format metadata, bridge state, and platform resource state.

## Important APIs/Data Structures
Important structures include `struct sun8i_a83t_mipi_csi2_format`, `struct sun8i_a83t_mipi_csi2_bridge`, and `struct sun8i_a83t_mipi_csi2_device`. The device embeds regmap, module/MIPI/misc clocks, reset, D-PHY pointer, and bridge state.

## Control Flow
The header provides shared state for platform resource setup, D-PHY registration, async notifier callbacks, subdev pad operations, and stream control.

## Dependencies
It includes generic PHY, regmap, reset, V4L2 device, and V4L2 fwnode headers. The bridge state depends on V4L2 subdev, media pad, endpoint, notifier, media-bus format, and mutex types.

## Integration Points
The D-PHY file uses this device structure to reach the shared regmap. The receiver implementation uses endpoint lane counts and `source_subdev` established by async binding.

## Risks
The bridge assumes one sink and one source pad. `source_subdev` must be established before stream-on. Clock/reset fields must be acquired and enabled in the order expected by runtime PM.

## Test/Build Signals
Compilation validates shared declarations across the receiver and D-PHY implementation. Runtime validation includes correct endpoint lane count parsing and media-bus format locking.
