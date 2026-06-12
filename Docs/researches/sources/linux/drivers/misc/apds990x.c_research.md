# Research: sources/linux/drivers/misc/apds990x.c

## Purpose
Implements an I2C driver for APDS990x combined ambient light and proximity sensors, exposing custom sysfs controls for lux, proximity, thresholds, calibration, reporting rate, and power state.

## Important APIs/Data Structures
`struct apds990x_chip` holds platform data, I2C client, mutex, regulators, waitqueue, runtime state, calibration factors, thresholds, latest ALS/proximity readings, and chip id. Register helpers wrap SMBus byte/word reads and writes with command bits. The sysfs group contains attributes including `lux0_input`, `lux0_rate`, `lux0_calibscale`, proximity enable/raw/reporting mode, threshold values, `chip_id`, and `power_state`.

## Control Flow
Probe validates mandatory platform data, defaults calibration factors when absent, gets/enables regulators, detects chip id/revision, configures timing/gain/persistence, enables runtime PM, creates sysfs, and requests a threaded IRQ. IRQ handling acknowledges ALS/proximity interrupts, reads ADC data, computes lux, adjusts ALS gain, refreshes thresholds, updates proximity hysteresis, wakes lux readers, and notifies sysfs. Power-state writes use runtime PM; suspend/runtime suspend disable the chip and regulators, while resume re-enables and reconfigures.

## Dependencies
Depends on I2C SMBus, regulators `Vdd` and `Vled`, platform data and chip factors from APDS headers, IRQ threading, wait queues, sysfs, mutexes, and runtime/system PM.

## Integration Points
Registers as I2C id `"apds990x"`. Board/platform code must provide `apds990x_platform_data`, optional resource setup/release callbacks, and an IRQ. Userspace integrates through custom device sysfs files.

## Risks
The driver is platform-data-only and rejects devices without it. Lux results depend heavily on calibration factors and adaptive gain. IRQ-driven ALS freshness means `lux0_input` can time out. Threshold conversion approximates lux to clear-channel thresholds based on the latest IR ratio. Proximity readings are suppressed on ALS saturation at minimum gain to reduce false positives.

## Test/Build Signals
Build should validate platform data type visibility and PM ops. Runtime tests should cover regulator failures, chip detect ids, IRQ-driven lux wakeup, gain changes under saturation/low light, proximity hysteresis, sysfs threshold validation, runtime suspend behavior, and remove cleanup.
