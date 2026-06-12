# Research: sources/linux/drivers/iio/chemical/sunrise_co2.c

## Purpose
This I2C IIO driver supports the Senseair Sunrise 006-0-0007 CO2 sensor. It exposes CO2 concentration, chip temperature, calibration triggers, and decoded error-status attributes.

## Important APIs/Data Structures
`struct sunrise_dev` stores the I2C client, custom regmap, IIO mutex, and whether the adapter supports ignored NAK wakeups. `sunrise_regmap_read()` and `sunrise_regmap_write()` implement the device-specific wake-then-access sequence. `calib_data[]` maps factory/background calibration commands to completion bits. `sunrise_channels[]` exposes CO2 and temperature channels.

## Control Flow
Probe checks SMBus byte/block support, allocates the IIO device, initializes the custom regmap bus, detects protocol-mangling support for wake NAK handling, then registers the IIO device. Reads lock the I2C segment to preserve the wake session, access registers through regmap, and convert scale metadata. Calibration sysfs writes issue a command and poll status for up to 30 seconds.

## Dependencies
It depends on I2C/SMBus, regmap, mutexes, `read_poll_timeout()`, bit operations, time constants, and IIO core/ext-info APIs.

## Integration Points
The OF compatible is `senseair,sunrise-006-0-0007`. Userspace integration includes `in_concentration_co2_raw/scale`, temperature raw/scale, `calibration_factory`, `calibration_background`, `error_status`, and `error_status_available`.

## Risks
Wakeup intentionally generates a NAK; adapters without protocol mangling may log noisy errors. The custom regmap operations bypass normal bus locking and rely on wrappers to lock the segment. Calibration can block for many seconds. Error-status output is empty when no bits are set.

## Test/Build Signals
Build requires I2C, SMBus block support, regmap, and IIO. Runtime checks include successful wake/read transactions, stable CO2/temp reads, error-status enumeration, both calibration paths completing or timing out cleanly, and operation on adapters with and without `I2C_FUNC_PROTOCOL_MANGLING`.
