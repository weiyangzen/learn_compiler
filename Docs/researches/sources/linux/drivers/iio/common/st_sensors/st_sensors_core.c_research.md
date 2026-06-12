# Research: sources/linux/drivers/iio/common/st_sensors/st_sensors_core.c

## Purpose
Implements shared initialization, register manipulation, ODR/full-scale control, data-ready IRQ setup, raw sample reads, ID checks, and sysfs helper output for STMicroelectronics IIO sensors.

## Important APIs/Data Structures
- `st_sensors_write_data_with_mask()` wraps `regmap_update_bits()` for masked register fields.
- Exported helpers include debugfs reg access, ODR setup, enable control, axis enable, power supply enable, sensor initialization, data-ready IRQ toggling, full-scale-by-gain, raw info reads, settings lookup, ID verification, and sysfs available-list emitters.
- `struct st_sensor_data` supplies regmap, settings, ODR, full-scale, IRQ pin state, buffer data, and locking.
- `struct st_sensor_settings` describes per-chip register addresses, masks, available ODRs/full-scales, data-ready routing, boot time, and supported names.

## Control Flow
Initialization creates the ODR mutex, overlays firmware/platform data, validates data-ready pin configuration, disables the device and data-ready IRQs, applies full-scale and ODR, sets BDU/DAS bits, configures open-drain interrupt mode if requested, and enables all axes. Raw direct reads claim direct mode, enable the sensor, sleep for boot time scaled by ODR, read and shift channel data, then disable the sensor. ODR and enable paths coordinate when power and ODR share the same register field.

## Dependencies
Depends on IIO core, regmap, regulator bulk helpers, mutexes, firmware properties, unaligned reads, and ST common public structures from `linux/iio/common/st_sensors.h`.

## Integration Points
Concrete ST accelerometer, gyro, magnetometer, pressure, and similar drivers call these exported helpers after selecting their settings table. Bus helpers populate `sdata->regmap`; trigger and buffer helpers rely on data-ready and buffer fields configured here.

## Risks
ODR/full-scale matching returns `-EINVAL` if tables are not terminated with zero entries as expected. `st_sensors_sysfs_*_avail()` writes `buf[len - 1] = '\n'`, so empty availability tables would underflow. Raw reads enable and disable the sensor around each read, which can interfere with concurrent buffered operation unless direct-mode claiming is respected.

## Test/Build Signals
Build signals are namespace exports in `IIO_ST_SENSORS`. Runtime validation includes successful regulator enable, Who-Am-I reads, ODR/full-scale sysfs operations, raw direct reads, and data-ready IRQ routing behavior.
