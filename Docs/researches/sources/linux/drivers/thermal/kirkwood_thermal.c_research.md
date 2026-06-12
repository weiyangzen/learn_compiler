# Research: sources/linux/drivers/thermal/kirkwood_thermal.c

## Purpose
`kirkwood_thermal.c` provides a simple Marvell Kirkwood thermal sensor driver. It maps a single sensor register, converts the raw value with a fixed formula, and exposes a tripless thermal zone.

## Important APIs and Data Structures
`struct kirkwood_thermal_priv` holds the mapped sensor register. `kirkwood_get_temp()` validates the hardware-ready bit, extracts a 9-bit raw temperature code, and computes millidegrees Celsius. The thermal zone operation table contains only `.get_temp`.

## Control Flow
Probe allocates private state, maps resource 0, registers a tripless thermal zone named `kirkwood_thermal`, enables the zone, and stores the thermal zone pointer for removal. Temperature reads use `readl_relaxed()`, reject invalid samples with `-EIO`, and apply the documented `(322 - raw) / 1.3625` conversion scaled to millidegrees. Remove unregisters the thermal zone.

## Dependencies
The driver depends on platform MMIO mapping, OF matching, module platform driver registration, and the thermal core tripless zone API. It matches `marvell,kirkwood-thermal`.

## Integration Points
The driver integrates directly with the thermal framework as a standalone zone and does not use OF thermal trip parsing. Consumers observe it through the thermal sysfs interface after `thermal_zone_device_enable()`.

## Risks
The register formula is hard-coded and assumes the Kirkwood-specific bit layout. The driver fails reads when the valid bit is clear, with no retry or debounce. Because it registers a tripless zone, policy decisions must come from userspace or other platform configuration rather than DT trips.

## Test and Build Signals
Build coverage requires the platform thermal driver and OF. Runtime success is a registered and enabled `kirkwood_thermal` zone. Failure signals include resource mapping errors, thermal-zone registration failure, enable failure, and `-EIO` from invalid sensor samples.
