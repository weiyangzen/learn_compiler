# Research: sources/linux/drivers/media/platform/samsung/exynos4-is/fimc-is-sensor.h

## Purpose
This header defines FIMC-IS sensor metadata structures, known firmware sensor IDs, S5K6A3 constants, and the sensor driver-data lookup prototype.

## Important APIs/data structures
Important definitions include `S5K6A3_OPEN_TIMEOUT`, `S5K6A3_SENSOR_WIDTH`, `S5K6A3_SENSOR_HEIGHT`, `enum fimc_is_sensor_id`, I2C control bus constants, `struct sensor_drv_data`, `struct fimc_is_sensor`, and `fimc_is_sensor_get_drvdata()`.

## Control flow
There is no executable flow. The structures provide parsed sensor metadata that FIMC-IS core stores in `struct fimc_is::sensor[]`.

## Dependencies
The header includes OF and Linux type definitions.

## Integration points
`fimc-is.h` embeds `struct fimc_is_sensor sensor[FIMC_IS_SENSORS_NUM]`, `fimc-is.c` fills the entries from device tree, and `fimc-is-sensor.c` supplies compatible-specific firmware IDs.

## Risks
The constants and IDs must match firmware expectations. The width/height constants are defined here but not used by the listed code, so they can become stale documentation if sensor support evolves.

## Test/build signals
Build signals include correct type visibility for FIMC-IS core and sensor lookup code. Runtime signals are successful sensor metadata parsing and firmware sensor-open behavior.
