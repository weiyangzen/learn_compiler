# Research: sources/linux/drivers/iio/proximity/srf08.c

## Purpose
This file implements an I2C IIO distance driver for Devantech SRF02, SRF08, and SRF10 ultrasonic rangers. It triggers centimeter ranging, polls for readiness via software revision reads, exposes raw distance and scale, and adds range/sensitivity sysfs attributes where the hardware supports them.

## Important APIs/Data Structures
`enum srf08_sensor_type` distinguishes SRF02, SRF08, and SRF10. `struct srf08_chip_info` provides sensitivity tables/defaults and default range. `struct srf08_data` stores the I2C client, selected sensitivity, range in millimeters, mutex, sensor type, and chip info. The channel is a signed 16-bit `IIO_DISTANCE` scan channel with timestamp; SRF08/SRF10 use an attribute group for max range and sensitivity.

## Control Flow
Probe checks SMBus byte/word functionality, allocates the IIO device, selects chip info and `iio_info` by sensor type, sets up a triggered buffer, writes default range and sensitivity when nonzero, and registers the device. Ranging writes command `0x51`, waits based on configured range, polls software revision up to four times for readiness, then reads the first echo word using swapped SMBus word order.

## Dependencies
The driver depends on I2C SMBus byte-data and word-data transactions, IIO triggered buffers, IIO sysfs helpers, mutexes, and delay helpers. It uses `iio_str_to_fixpoint()` for decimal range writes.

## Integration Points
OF compatibles and I2C IDs cover `devantech,srf02`, `devantech,srf08`, and `devantech,srf10`. IIO userspace reads raw distance in centimeters with a 0.01 m scale. SRF08/SRF10 expose `sensor_max_range`, `sensor_max_range_available`, `sensor_sensitivity`, and `sensor_sensitivity_available`; SRF02 omits those attributes.

## Risks
Readiness detection treats software revision values of 0 or 255 as not ready, so unusual firmware values could fail. Range writes must be exact multiples of 43 mm between 43 mm and 11008 mm. The triggered-buffer handler locks around buffer push after `srf08_read_ranging()` already locked/unlocked, which is harmless but not needed for register access. Default register values cannot be read back, so driver state is authoritative for range/sensitivity.

## Test/Build Signals
Build requires I2C, IIO sysfs, and IIO triggered-buffer support. Tests should cover all three sensor types, default range/sensitivity writes, invalid range modulus, sensitivity table rejection, direct raw reads, buffer reads, and readiness polling failures.
