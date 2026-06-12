# Research: sources/linux/drivers/soc/versatile/soc-realview.c

## Purpose
Registers ARM RealView SoC bus metadata from a syscon system ID register and exposes custom manufacturer, board, FPGA/architecture, and build attributes.

## Important APIs/Data Structures
Uses `realview_soc_of_match`, global `realview_coreid`, custom sysfs attributes `manufacturer`, `board`, `fpga`, and `build`, and `struct soc_device_attribute`. `realview_arch_str` decodes the architecture field.

## Control Flow
The built-in platform driver probes matched RealView SoC nodes, resolves a `regmap` phandle, allocates SoC attributes, copies the compatible string as `soc_id`, registers the SoC device, adds a devm action to unregister it, reads `REALVIEW_SYS_ID_OFFSET`, and logs the raw core ID and HBI board number.

## Dependencies
Depends on OF platform probing, a `regmap` phandle, syscon/regmap support, SoC bus registration, devm cleanup actions, and built-in platform-driver registration.

## Integration Points
Publishes RealView identity through the SoC bus for multiple RealView compatible strings and is compiled through `CONFIG_SOC_REALVIEW`. The custom attribute group is attached to the SoC device.

## Risks
Attributes read from global `realview_coreid`, but the SoC device is registered before the regmap read populates it, creating a small ordering oddity during probe. Multiple RealView instances would overwrite global state. The comment notes remaining FIXME work for SoC sysfs attributes even though a custom group is registered.

## Test/Build Signals
Build with `CONFIG_SOC_REALVIEW`. Runtime signals include probe on a matched RealView node, a successful syscon ID read, a `RealView Syscon Core ID` log, SoC bus registration, and custom attributes decoding the same raw ID.
