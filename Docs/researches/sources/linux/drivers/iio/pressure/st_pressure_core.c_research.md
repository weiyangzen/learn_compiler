# Research: sources/linux/drivers/iio/pressure/st_pressure_core.c

## Purpose
This is the shared core for STMicroelectronics pressure sensors. It defines supported sensor settings, IIO channels, scaling/offset rules, sampling-frequency controls, trigger ops, and common probe logic used by I2C and SPI wrappers.

## Important APIs/Data Structures
Channel tables describe common 24-bit pressure/16-bit temperature layouts, LPS001WP-specific 16-bit pressure, and LPS22HB-style channels. `st_press_sensors_settings[]` maps WAI ids, supported names, ODR tables, power registers, full-scale gains, BDU bits, data-ready IRQ registers, SPI 3-wire bits, and boot times. `st_press_get_settings()` and `st_press_common_probe()` are exported in namespace `IIO_ST_SENSORS`.

## Control Flow
Transport drivers identify a device name and store the matching settings in `struct st_sensor_data`, then call `st_press_common_probe()`. The core verifies the device id, configures channel metadata and default full-scale/ODR, chooses default data-ready platform data if appropriate, initializes the sensor through common ST helpers, allocates the ring buffer, optionally allocates a trigger, and registers the IIO device. Read/write raw hooks delegate raw reads and ODR writes to the common ST sensor layer and format pressure/temp scale and offset.

## Dependencies
The core depends on the ST common sensor framework, IIO sysfs/trigger APIs, unaligned helpers, mutex/module infrastructure, and `st_pressure.h`.

## Integration Points
`st_pressure_i2c.c` and `st_pressure_spi.c` supply bus configuration and call the common probe. User space sees raw pressure/temp channels, scales, optional offsets, sampling-frequency availability, and buffers/triggers when IRQs exist.

## Risks
Settings are dense register tables; a wrong mask/value for a variant affects power, ODR, data-ready, or SPI behavior. The attribute list contains the sampling-frequency attribute twice, which may be benign or may indicate duplicated sysfs exposure risk. String-based settings lookup requires transport modalias/name normalization to be correct.

## Test/Build Signals
Build transports with the ST common sensor framework and IIO buffer/trigger options. Runtime tests should cover id verification, raw/scale/offset reads for representative channel layouts, ODR writes, no-IRQ direct mode, IRQ-triggered buffers, and each supported compatible/name family.

