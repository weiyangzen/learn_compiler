# Research: sources/linux/drivers/thermal/dove_thermal.c

## Purpose
This Marvell Dove driver initializes a simple on-chip thermal sensor and exposes it as a tripless thermal zone.

## Important APIs/Data Structures
`struct dove_thermal_priv` stores sensor and control MMIO bases. `dove_init_sensor()` performs the hardware setup and waits for a valid raw value. `dove_get_temp()` converts the raw register field into millicelsius.

## Control Flow
Probe maps two MMIO resources, initializes the sensor, registers a tripless thermal zone named `"dove_thermal"`, enables it, and stores the zone for remove. Remove unregisters the zone.

## Dependencies
The driver depends on platform MMIO resources, OF matching, delay loops, and thermal tripless-zone registration.

## Integration Points
It binds `"marvell,dove-thermal"` and integrates with the thermal core as a polling-only zone without OF thermal-zone trip definitions.

## Risks
Initialization relies on a bounded wait for the raw temperature field to become nonzero. The conversion formula is hardware-specific and has no calibration table. There are no trips or interrupts in the driver itself.

## Test/Build Signals
Build with thermal framework and OF platform support. Runtime signals include successful mapping of both resources, no timeout in `dove_init_sensor()`, and a readable `dove_thermal` zone.
