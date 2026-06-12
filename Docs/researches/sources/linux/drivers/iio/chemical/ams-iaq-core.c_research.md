# Research: sources/linux/drivers/iio/chemical/ams-iaq-core.c

## Purpose
This I2C IIO driver supports AMS iAQ-Core VOC sensors. It exposes processed equivalent CO2, resistance, and TVOC measurements from the sensor's nine-byte measurement frame.

## Important APIs/data structures
`struct ams_iaqcore_reading` stores big-endian CO2 ppm, status, resistance, and VOC ppb fields. `struct ams_iaqcore_data` stores the I2C client, mutex, last-update jiffies, and cached reading buffer. `ams_iaqcore_channels[]` maps the three output values to IIO channel types and addresses.

## Control flow
Probe allocates an IIO device, initializes state, sets `last_update` so the first read fetches immediately, and registers direct-mode channels. Reads require `IIO_CHAN_INFO_PROCESSED`, take the mutex, refresh the frame at most once per second, and decode the requested field from the cached buffer.

## Dependencies
The driver depends on raw `i2c_transfer()` reads, jiffies/HZ rate limiting, mutexes, endian helpers, and IIO direct channels.

## Integration points
It binds as `ams-iaq-core` and OF compatible `ams,iaq-core`. Userspace sees CO2 concentration, resistance, and VOC concentration processed attributes.

## Risks
The code compares `i2c_transfer()` return value to the byte count even though the API normally returns message count, so the success condition is unusual. The status byte is stored but not interpreted. Reads within one second return cached data.

## Test/build signals
Build with I2C and IIO. Runtime checks include first-read refresh, one-second cache behavior, field endian decoding, unit formats for CO2/VOC/resistance, and error behavior for failed transfers.
