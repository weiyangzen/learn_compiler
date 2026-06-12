# Research: sources/linux/drivers/iio/light/adjd_s311.c

## Purpose
`adjd_s311.c` implements an I2C IIO driver for the Avago ADJD-S311-CR999 digital color sensor. It exposes red, green, blue, and clear 10-bit intensity channels with configurable capacitance gain and integration time, plus triggered-buffer capture.

## Important APIs/data structures
- `struct adjd_s311_data` stores the `struct i2c_client`.
- Register macros describe control, capacitance, integration, data, and offset registers.
- `ADJD_S311_CHANNEL()` defines four modified `IIO_INTENSITY` channels with raw, hardware gain, and integration-time attributes.
- `adjd_s311_req_data()` starts a conversion by setting `ADJD_S311_CTRL_GSSR` and polls until conversion completes.
- `adjd_s311_read_raw()` and `adjd_s311_write_raw()` implement per-channel data, gain, and integration-time access.
- `adjd_s311_trigger_handler()` collects active scan channels into a timestamped buffer sample.

## Control flow
Probe allocates the IIO device, stores the I2C client, installs channel metadata, enables direct mode, sets up a triggered buffer, and registers the device. Direct raw reads first request a fresh conversion and then read the selected 16-bit data register masked to 10 bits. Gain and integration-time reads access the per-channel capacitance and integration registers. Writes validate range limits before updating the corresponding register. Triggered-buffer reads request one conversion, iterate active channels, read each selected data register, push the scan, and notify trigger completion.

## Dependencies
The driver depends on I2C SMBus byte/word operations, IIO core, IIO triggered-buffer helpers, trigger consumers, sysfs helpers, bitmap iteration through `iio_for_each_active_channel()`, and sleep delays for conversion polling.

## Integration points
It binds through the I2C device ID `adjd_s311` and exposes IIO intensity channel attributes and buffered scan data. It integrates with generic IIO triggers through `devm_iio_triggered_buffer_setup()`.

## Risks
Conversion polling uses a fixed ten tries with 20 ms sleeps; slow hardware or bus latency can return `-EIO`. The driver notes missing calibration, offset mode, and sleep mode support. Integration-time comments are based on measurement rather than documented units, so userspace interpretation is approximate. There is no explicit mutex around direct reads/writes and triggered reads, so concurrent access relies on IIO direct/buffer discipline and I2C transaction serialization.

## Test/build signals
Build coverage comes from enabling `CONFIG_ADJD_S311`. Runtime signals include successful probe on I2C address-compatible hardware, raw values in the 0..1023 range, accepted gain values 0..15, accepted integration values 0..4095 micro-format, and triggered-buffer scans with active RGB/clear channels.
