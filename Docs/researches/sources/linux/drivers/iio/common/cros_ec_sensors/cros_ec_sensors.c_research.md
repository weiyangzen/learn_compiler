# Research: sources/linux/drivers/iio/common/cros_ec_sensors/cros_ec_sensors.c

## Purpose
This driver exposes ChromeOS EC 3-axis accelerometer, gyroscope, and magnetometer sensors as IIO devices. It provides raw reads, calibration offset/scale handling, sample frequency/range control, and buffered capture through the shared EC sensor core.

## Important APIs/Data Structures
`struct cros_ec_sensors_state` embeds the shared core and contains up to three axis channels plus timestamp. `cros_ec_sensors_read()` handles raw/calibration/scale/sample-frequency reads. `cros_ec_sensors_write()` handles calibration and range/sample-frequency writes. Channels are constructed dynamically according to EC-reported motion sensor type.

## Control Flow
Probe initializes the shared core as a physical device, creates X/Y/Z channels with type-specific IIO channel type, adds timestamp, selects LPC shared-memory reads for eligible accel/gyro devices or host-command reads otherwise, and registers with push-data support. Reads and writes serialize on the core command mutex and delegate common sample-frequency operations to the core.

## Dependencies
It depends on ChromeOS EC motion-sense protocol, shared `cros_ec_sensors_core` exports, IIO core/buffer APIs, and platform data identifying the EC sensor.

## Integration Points
Platform IDs are `cros-ec-accel`, `cros-ec-gyro`, and `cros-ec-mag`. The driver uses core ext-info for calibration and ID attributes and core PM ops to restore range on resume.

## Risks
Scale conversion is type-specific and precision-sensitive. Older EC firmware may not support calibration scale reads, so the driver falls back to unity scale. LPC reads are only selected when the EC exposes readmem and the sensor is not magnetometer.

## Test/Build Signals
Build requires `CONFIG_IIO_CROS_EC_SENSORS` and the core. Runtime checks include X/Y/Z raw reads, scale and calibration read/write, sample-frequency read/write and availability, buffered FIFO or triggered samples, and range restoration after suspend/resume.
