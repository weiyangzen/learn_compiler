# Research: sources/linux/drivers/iio/chemical/ags02ma.c

## Purpose
This I2C IIO driver supports the Aosong AGS02MA TVOC sensor. It exposes one VOC concentration channel with raw readings and a ppb-to-IIO scale.

## Important APIs/data structures
`struct ags02ma_data` stores the I2C client. `struct ags02ma_reading` describes the sensor response: big-endian 32-bit data plus CRC byte. `ags02ma_register_read()` performs command, processing delay, response read, CRC8 verification, and endian conversion.

## Control flow
Probe allocates the IIO device, populates the CRC8 table, reads the version register with the shorter processing delay, stores client state, and registers a single-channel direct IIO device. Raw reads send register `0x00`, sleep for the TVOC processing delay, receive five bytes, validate CRC, and return the 32-bit value. Scale returns `0 + 100 nA-style nanounits`, representing ppb conversion through IIO's concentration units.

## Dependencies
The driver depends on I2C master send/receive, CRC8 helpers, sleep delays, IIO direct read callbacks, and module I2C registration.

## Integration points
It binds to I2C ID `ags02ma` and OF compatible `aosong,ags02ma`. Userspace consumes one modified `IIO_CONCENTRATION` VOC channel.

## Risks
Processing delays are fixed and long for TVOC reads. The receive path only treats negative return values as I2C errors and relies on CRC to catch malformed short responses. CRC table initialization must happen before any reads.

## Test/build signals
Build with I2C, IIO, and CRC8. Runtime checks include successful version read at probe, CRC failure handling, raw TVOC read latency, scale reporting, and binding through both I2C ID and OF compatible.
