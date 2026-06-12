# Research: sources/linux/include/linux/tegra-mipi-cal.h

## Purpose
Declares the Tegra MIPI calibration provider and consumer interface.

## Important APIs/Data Structures
`struct tegra_mipi_device` stores provider ops, platform device, and pad bitmask. `struct tegra_mipi_ops` supplies `enable`, `disable`, `start_calibration`, and `finish_calibration` callbacks. Public functions register a provider, request/free a calibration device, and invoke each operation.

## Control Flow
A provider registers ops for a device node. Consumers request a MIPI calibration device, enable it, start calibration, finish calibration, disable it, and free the handle.

## Dependencies
The header references `struct device`, `struct device_node`, and `struct platform_device`, normally provided by device-tree and platform-device include context.

## Integration Points
Tegra camera/display/CSI/DSI drivers integrate with calibration hardware through this abstraction rather than touching calibration registers directly.

## Risks
Consumers must sequence enable/calibrate/disable correctly. Provider callbacks can fail and their errors must be propagated. Pad bitmasks must match SoC routing.

## Test/Build Signals
Build Tegra display/camera users. Runtime tests should validate provider registration through device tree, request failure handling, and calibration sequencing around link bring-up.
