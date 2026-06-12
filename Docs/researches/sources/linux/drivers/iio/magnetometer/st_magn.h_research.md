# Research: sources/linux/drivers/iio/magnetometer/st_magn.h

## Purpose
Declares the shared STMicroelectronics magnetometer device names and buffer/trigger entry points used by the ST magnetometer core plus I2C/SPI bus wrappers.

## Important APIs/Data Structures
The header exports constants such as `LIS3MDL_MAGN_DEV_NAME`, `LSM303AGR_MAGN_DEV_NAME`, and `IIS2MDC_MAGN_DEV_NAME`. It conditionally declares `st_magn_allocate_ring()` and `st_magn_trig_set_state()` when `CONFIG_IIO_BUFFER` is enabled, otherwise provides a no-op ring allocator and a null trigger-state hook.

## Control Flow
There is no runtime control flow in this header. Its compile-time branch controls whether buffered/triggered support is wired into `st_magn_core.c`.

## Dependencies
Includes `<linux/types.h>` and the ST common sensor header for IIO/common ST sensor types.

## Integration Points
Included by `st_magn_core.c`, `st_magn_buffer.c`, `st_magn_i2c.c`, and `st_magn_spi.c`. Bus drivers use the device-name constants to select entries from the shared settings table.

## Risks
The no-op buffer fallback means code that compiles without `CONFIG_IIO_BUFFER` loses triggered-buffer behavior silently by design. Device-name mismatches across this header, ID tables, and settings tables cause probe failures.

## Test/Build Signals
Build should be checked with and without `CONFIG_IIO_BUFFER`/`CONFIG_IIO_TRIGGER` to exercise both declarations and inline fallback paths.
