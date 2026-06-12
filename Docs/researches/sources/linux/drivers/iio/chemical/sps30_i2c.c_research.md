# Research: sources/linux/drivers/iio/chemical/sps30_i2c.c

## Purpose
This file implements the SPS30 I2C transport. It frames Sensirion I2C commands, validates CRC-protected words, exposes transport operations to the SPS30 core, and binds the `sensirion,sps30` I2C device.

## Important APIs/Data Structures
`sps30_i2c_command()` is the central command helper. `sps30_i2c_ops` implements `struct sps30_ops` with start/stop, measurement read, reset, cleaning-period, fan-cleaning, and info callbacks. A CRC8 table uses polynomial `0x31`. Command constants cover measurement, readiness, reset, fan cleaning, period, serial number, and firmware version.

## Control Flow
Probe verifies `I2C_FUNC_I2C`, populates CRC8, then calls `sps30_probe()`. Start measurement requests big-endian IEEE754 data. Reads sleep up to one second, check measurement-ready status, then read the requested number of 32-bit measurement values. Reset sleeps 500 ms and issues a stop command to recover the bus after reset glitches.

## Dependencies
It depends on I2C, CRC8, delay helpers, unaligned endian helpers, and `sps30.h`. It imports the `IIO_SPS30` namespace from the core.

## Integration Points
The core handles all IIO registration and sysfs ABI. This transport supplies hardware command execution and device-info logging for serial number and firmware version.

## Risks
The sensor does not support repeated starts, so transfers are split into send and receive operations. CRC stripping assumes every two data bytes are followed by one CRC byte. Measurement readiness uses `buf[1]`, so protocol layout changes would break timeout detection.

## Test/Build Signals
Build should resolve the `IIO_SPS30` import. Runtime signals include serial number and firmware logs, successful PM channel reads, CRC error rejection, cleaning-period read/write, and correct timeout behavior when data is not ready.
