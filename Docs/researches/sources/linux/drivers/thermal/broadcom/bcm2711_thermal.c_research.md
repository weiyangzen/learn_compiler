# Research: sources/linux/drivers/thermal/broadcom/bcm2711_thermal.c

## Purpose
This driver reads the BCM2711 AVS ring-oscillator temperature status register through a parent syscon and exposes it as a thermal-of zone.

## Important APIs/Data Structures
`struct bcm2711_thermal_priv` stores the syscon `regmap` and registered `thermal_zone_device`. `bcm2711_get_temp()` is the thermal callback and applies the zone slope and offset to the masked AVS status value. The match table binds `"brcm,bcm2711-thermal"`.

## Control Flow
Probe allocates private data, obtains the parent node, converts it to a regmap via `syscon_node_to_regmap()`, registers thermal zone 0 with `devm_thermal_of_zone_register()`, and attaches hwmon sysfs via `devm_thermal_add_hwmon_sysfs()`. Temperature reads mask and shift `AVS_RO_TEMP_STATUS`.

## Dependencies
The file depends on OF platform binding, `MFD_SYSCON`, `regmap`, the thermal framework, and local `thermal_hwmon.h`.

## Integration Points
It relies on the parent syscon node to provide the AVS register map and on device-tree thermal-zone data for slope/offset calibration.

## Risks
The driver assumes its device has a valid parent syscon; a direct MMIO node will fail. Bad slope/offset data yields incorrect temperatures. There is no IRQ support, so polling policy comes from the thermal core and DT.

## Test/Build Signals
Build with `CONFIG_BCM2711_THERMAL`, `CONFIG_THERMAL_OF`, and `CONFIG_MFD_SYSCON`. Runtime success is zone registration, readable hwmon attributes, and no probe error about missing regmap.
