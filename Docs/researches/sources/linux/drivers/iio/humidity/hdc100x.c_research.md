# Research: sources/linux/drivers/iio/humidity/hdc100x.c

## Purpose
This I2C IIO driver supports TI HDC1000/HDC1008/HDC1010/HDC1050/HDC1080 humidity and temperature sensors with direct reads, heater control, configurable integration time, and triggered buffered acquisition.

## Important APIs/Data Structures
- `struct hdc100x_data` stores I2C client, lock, cached config, integration times, and timestamp-aligned scan buffer.
- `hdc100x_int_time` and `hdc100x_resolution_shift` map IIO integration-time requests to config register bits.
- `hdc100x_channels` exposes temperature, humidity, heater current output, and soft timestamp.
- `hdc100x_update_config()`, `hdc100x_get_measurement()`, and `hdc100x_trigger_handler()` are the main hardware paths.

## Control Flow
Probe verifies I2C capabilities, initializes default integration times, disables acquisition mode, sets up a triggered buffer, and registers the device. Direct raw reads claim direct mode, start a single measurement by writing the channel address, wait for integration time, then receive the 16-bit value. Buffered mode enables acquisition mode and the trigger handler performs a dual read starting at the temperature register.

## Dependencies
Uses SMBus byte/word writes, raw I2C receives, mutexes, cleanup guards, IIO sysfs attributes, triggered buffers, and OF/ACPI/I2C matching.

## Integration Points
Matches TI HDC100x compatibles, I2C IDs, and ACPI ID `TXNW1010`. IIO attributes expose integration-time and heater availability.

## Risks
The driver does not identify exact chip variant at runtime. Measurements depend on fixed sleeps rather than data-ready polling. Config is cached in software and must stay synchronized with successful writes.

## Test/Build Signals
Build requires `CONFIG_HDC100X`, I2C, `IIO_BUFFER`, and `IIO_TRIGGERED_BUFFER`. Runtime signals include I2C functionality checks, config writes, measurement transfer errors, and triggered buffer setup.
