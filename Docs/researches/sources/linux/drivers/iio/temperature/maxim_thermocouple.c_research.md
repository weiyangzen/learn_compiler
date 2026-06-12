# Research: sources/linux/drivers/iio/temperature/maxim_thermocouple.c

## Purpose
`maxim_thermocouple.c` supports Maxim MAX6675 and MAX31855-family SPI thermocouple sensors. It exposes thermocouple temperature, and for MAX31855 devices, cold-junction temperature and triggered-buffer capture.

## Important APIs/Data Structures
`struct maxim_thermocouple_chip` describes channel layout, scan masks, read size, and status bit for each chip family. `struct maxim_thermocouple_data` stores the SPI device, chip descriptor, thermocouple type character, and aligned raw/timestamp buffer. Channel specs encode scan layouts for 16-bit MAX6675 and 32-bit MAX31855 frames.

## Control Flow
Probe selects a chip descriptor from SPI ID data, allocates IIO state, sets channel metadata, sets thermocouple type character, configures a triggered buffer, warns on generic MAX31855 ID use, and registers IIO. Direct reads claim direct mode, read the full SPI frame, check the chip-specific invalid/status bit, shift and sign-extend the requested channel field, then return raw. Triggered-buffer reads fetch a full frame and push it with a timestamp.

## Dependencies
The driver depends on SPI, IIO core, IIO sysfs helpers, IIO triggers, and triggered-buffer support. Kconfig selects IIO buffer and triggered buffer for this driver.

## Integration Points
SPI IDs and OF compatibles cover `max6675`, generic `max31855`, and specific MAX31855 thermocouple variants K/J/N/S/T/E/R. Userspace gets raw, scale, thermocouple type, optional ambient channel, and buffered samples.

## Risks
Specific MAX31855 variants all map to the MAX31855 chip descriptor; thermocouple type is represented only as a reported character. The triggered-buffer path does not validate status bits before pushing raw frames. Direct reads fail with `-EINVAL` for status-bit faults without detailed fault decoding.

## Test/Build Signals
Build requires SPI and IIO triggered buffer support. Runtime checks include correct frame size per chip, status-bit fault behavior, thermocouple type reporting for each ID, cold-junction channel availability for MAX31855, scan mask enforcement, and triggered-buffer sample format.
