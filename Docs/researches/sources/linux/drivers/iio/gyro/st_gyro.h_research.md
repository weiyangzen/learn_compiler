# Research: sources/linux/drivers/iio/gyro/st_gyro.h

## Purpose
This header defines ST gyroscope device-name constants and conditional buffer/trigger helper declarations shared by ST gyro core and bus drivers.

## Important APIs/Data Structures
- Device-name macros identify supported ST gyroscope variants such as `l3g4200d`, `l3gd20`, `l3gd20h`, `lsm330*_gyro`, and `lsm9ds0_gyro`.
- When `CONFIG_IIO_BUFFER` is enabled, `st_gyro_allocate_ring()` and `st_gyro_trig_set_state()` are declared.
- When buffer support is disabled, `st_gyro_allocate_ring()` becomes an inline no-op and `ST_GYRO_TRIGGER_SET_STATE` is `NULL`.

## Control Flow
The header has no runtime control flow. It controls compile-time linkage and feature availability for buffered versus non-buffered builds.

## Dependencies
It depends on generic ST sensor common definitions from `<linux/iio/common/st_sensors.h>` and basic kernel types.

## Integration Points
`st_gyro_core.c` uses the device-name constants and trigger macro, `st_gyro_buffer.c` implements buffer helpers, and I2C/SPI wrappers include core/common ST sensor interfaces.

## Risks
Conditional declarations must match Makefile composition. If `CONFIG_IIO_BUFFER` is disabled, core code must tolerate null trigger ops and no ring allocation.

## Test/Build Signals
Build with `CONFIG_IIO_ST_GYRO_3AXIS` both with and without `CONFIG_IIO_BUFFER`. Modpost should validate exported buffer symbols when enabled and no references when disabled.
