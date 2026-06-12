# Research: sources/linux/drivers/iio/chemical/scd4x.c

## Purpose
This is a complete I2C IIO driver for Sensirion SCD40/SCD41 CO2 sensors. It exposes CO2 concentration, temperature, humidity, pressure compensation, temperature offset calibration, automatic calibration, forced calibration, direct reads, triggered buffers, regulator control, and PM.

## Important APIs/Data Structures
`struct scd4x_state` holds the I2C client, mutex, and regulator. `enum scd4x_cmd` defines command opcodes. Key routines are `scd4x_read()`, `scd4x_write()`, `scd4x_write_and_fetch()`, `scd4x_read_raw()`, `scd4x_write_raw()`, and `scd4x_trigger_handler()`. `scd4x_channels[]` defines pressure output plus CO2, temperature, humidity, and timestamp channels.

## Control Flow
Probe initializes CRC8, enables `vdd`, stops any existing measurement, sets up a triggered buffer, starts periodic measurement, and registers the IIO device. Reads poll the data-ready command, read three CRC-protected words, and return raw/scaled values. Most configuration commands stop measurement first, wait for command execution, then restart measurement.

## Dependencies
The driver depends on I2C, regulator, CRC8, IIO core/buffer/trigger helpers, mutexes, sysfs attributes, and endian helpers.

## Integration Points
It binds `sensirion,scd40` and `sensirion,scd41`. The IIO ABI includes pressure compensation as an output channel, calibration sysfs attributes, direct raw values, scale/offset metadata, and buffered scans of the three measurement channels.

## Risks
The stop-command recursion in `scd4x_send_command()` is intentionally guarded by command checks; changes there could create recursion or measurement-state bugs. The driver sleeps 500 ms around configuration commands, so sysfs writes can be slow. `CMD_SET_AMB_PRESSURE` and `CMD_GET_AMB_PRESSURE` share opcode value and rely on transfer direction.

## Test/Build Signals
Build should include I2C and IIO buffer support. Runtime checks include successful probe with regulator present, raw/scaled CO2/temp/humidity reads, pressure/calibration writes, forced calibration status handling, buffer capture, and suspend/resume stopping and restarting measurement.
