# Research: sources/linux/drivers/thermal/thermal_mmio.c

## Purpose
This platform driver exposes simple MMIO-backed temperature sensors to the thermal framework. The current match data supports Amazon Annapurna Labs thermal hardware where an 8-bit register value is multiplied into millidegrees Celsius.

## Important APIs/Data Structures
`struct thermal_mmio` stores the mapped base, a read callback, a mask, and a scale factor. Important functions are `thermal_mmio_get_temperature()`, `thermal_mmio_probe()`, and SoC init helper `al_thermal_init()`. The thermal-zone ops table only supplies `.get_temp`.

## Control Flow
Probe allocates private state, maps resource 0, applies match-specific initialization, registers a device-tree thermal zone via `devm_thermal_of_zone_register()`, performs one temperature read, and logs the current value. Temperature reads call the configured MMIO read function, mask the raw value, multiply by `factor`, and return it.

## Dependencies
It depends on platform-device infrastructure, OF match data, `devm_platform_get_and_ioremap_resource()`, and thermal OF registration from the thermal core.

## Integration Points
The OF compatible `"amazon,al-thermal"` selects `al_thermal_init()`. Device-tree thermal zones bind this sensor through `devm_thermal_of_zone_register()` using sensor id 0.

## Risks
The driver assumes match data initializes `read_mmio`, `mask`, and `factor`; adding a compatible without init data would leave a null read callback. The conversion is linear and simple, so hardware needing calibration, signed values, or wider reads needs a new init/read path.

## Test/Build Signals
Build as a platform thermal driver with OF enabled. Runtime signals are successful resource mapping, thermal-zone registration, a probe log containing current temperature, and readable zone temperature from sysfs or netlink.
