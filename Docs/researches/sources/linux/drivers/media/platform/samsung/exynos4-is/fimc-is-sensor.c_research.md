# Research: sources/linux/drivers/media/platform/samsung/exynos4-is/fimc-is-sensor.c

## Purpose
This file maps supported FIMC-IS sensor device-tree compatibles to firmware sensor metadata.

## Important APIs/data structures
It defines `s5k6a3_drvdata` with sensor ID `FIMC_IS_SENSOR_ID_S5K6A3` and open timeout `S5K6A3_OPEN_TIMEOUT`, the `fimc_is_sensor_of_ids[]` OF match table, and `fimc_is_sensor_get_drvdata()`.

## Control flow
`fimc_is_sensor_get_drvdata()` calls `of_match_node()` against the local match table and returns the associated `sensor_drv_data` pointer when a compatible match exists, otherwise `NULL`.

## Dependencies
It depends on OF matching and definitions from `fimc-is-sensor.h`.

## Integration points
`fimc-is.c` calls this helper while parsing sensor child nodes below the ISP I2C bus. The returned metadata feeds `fimc_is_hw_open_sensor()`, which passes the firmware sensor ID and timeout into the open-sensor command flow.

## Risks
Only `samsung,s5k6a3` is supported here. Any board with another sensor compatible will fail FIMC-IS sensor parsing unless metadata is added. The function returns static data, so callers must not modify it.

## Test/build signals
Build signals are successful OF match table compilation. Runtime signals include `fimc_is_parse_sensor_config()` finding driver data for the sensor node and successful `HIC_OPEN_SENSOR` completion within the configured timeout.
