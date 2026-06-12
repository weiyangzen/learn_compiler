# Research: sources/linux/drivers/hwmon/vexpress-hwmon.c

## Purpose
This file implements a Versatile Express platform hwmon driver that exposes board sensor values provided by the VExpress configuration regmap. It supports voltage, current, temperature, power, and energy sensor node types, each with a label and one input attribute.

## Important APIs/Data Structures
`struct vexpress_hwmon_data` stores the registered hwmon device and VExpress config regmap. `struct vexpress_hwmon_type` associates a hwmon device name with an attribute-group list. Each sensor type has a small static attribute group: voltage uses `in1_*`, current uses `curr1_*`, temperature uses `temp1_*`, power uses `power1_*`, and energy uses `energy1_*`.

`vexpress_hwmon_u32_show()` reads register 0 and divides by a scale stored in the sensor attribute index. `vexpress_hwmon_u64_show()` reads registers 0 and 1, combines them into a 64-bit value, and divides by the attribute scale. `vexpress_hwmon_label_show()` returns the node's `label` property.

## Control Flow
`vexpress_hwmon_probe()` allocates state, stores driver data, obtains match data for the specific sensor type, initializes a VExpress config regmap with `devm_regmap_init_vexpress_config()`, and registers the hwmon device with the matched attribute groups. Attribute visibility hides label files when the OF node has no `label` property.

## Dependencies
The driver depends on platform devices, OF matching, hwmon/hwmon-sysfs, regmap, and the VExpress config API. Voltage support is conditionally compiled out when `CONFIG_REGULATOR_VEXPRESS` is enabled, because another subsystem may own voltage regulator exposure.

## Integration Points
Integration points are OF compatibles `arm,vexpress-volt`, `arm,vexpress-amp`, `arm,vexpress-temp`, `arm,vexpress-power`, and `arm,vexpress-energy`, plus `module_platform_driver(vexpress_hwmon_driver)`. Each compatible maps to a different hwmon name and attribute group through `.data` in the match table.

## Risks
The driver trusts the VExpress config regmap to provide values in expected units and only applies simple integer division. `vexpress_hwmon_label_show()` passes the label pointer directly to `sysfs_emit()`; visibility normally suppresses the label attribute when absent, so keeping that check correct matters. The driver has no writable limits, alarms, or caching, so every read is a direct config transaction.

## Test/Build Signals
Build signals are the OF table, conditional voltage block, `MODULE_ALIAS("platform:vexpress-hwmon")`, and `module_platform_driver()`. Tests should instantiate each compatible, verify labels appear only when the property exists, and validate 32-bit versus 64-bit read paths for energy.
