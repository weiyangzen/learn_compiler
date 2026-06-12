# Research: sources/linux/drivers/power/supply/ds2782_battery.c

## Purpose
Implements an I2C battery fuel-gauge driver for Maxim/Dallas DS2782 and DS2786 chips. It reports status, capacity, voltage, current, and temperature, and periodically emits uevents when status or capacity changes.

## Important APIs/Data Structures
`struct ds278x_info` stores the I2C client, power supply, descriptor, selected chip operations, delayed work, DS2786 sense resistor value, cached capacity, and cached status. `struct ds278x_battery_ops` abstracts current, voltage, and capacity conversions for DS2782 versus DS2786. An IDA allocates unique supply names.

## Control Flow
Probe verifies DS2786 platform data, allocates an ID, builds a name like `<client-name>-<num>`, selects chip ops from the I2C id table, registers the battery, initializes cached full status/capacity, sets up autocancel delayed work, and schedules polling. Property reads call chip-specific conversion helpers. The work function calls `ds278x_get_status()`, compares status/capacity with cached values, notifies on changes, and requeues after `DS278x_DELAY`.

## Dependencies
Uses I2C SMBus byte/word reads, swab conversion for register endianness, platform data for DS2786 `rsns`, IDA allocation, devm delayed-work helpers, and power-supply core.

## Integration Points
I2C ids are `"ds2782"` and `"ds2786"` under driver name `"ds2782-battery"`. DS2786 requires `struct ds278x_platform_data` with sense resistor data.

## Risks
The delay constant is `1000` jiffies rather than milliseconds, so poll interval depends on HZ. DS2782 current conversion depends on nonzero RSNSP register; DS2786 conversion depends on board platform data. Status inference is based only on current sign and capacity, with no explicit external-supply check.

## Test/Build Signals
Build registration is `module_i2c_driver()` with `MODULE_DEVICE_TABLE(i2c, ...)`. Runtime validation should inspect unique supply naming, periodic uevents, suspend/resume cancelling and rescheduling work, DS2782/DS2786 conversion differences, and DS2786 missing-platform-data rejection.
