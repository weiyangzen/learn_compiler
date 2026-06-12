# Research: sources/linux/drivers/iio/accel/st_accel.h

## Purpose

This header defines the shared naming and optional buffer/trigger interface for the STMicroelectronics accelerometer driver family. It is consumed by the common core plus I2C/SPI bus front ends.

## Important APIs/Data Structures

- Device-name macros such as `LIS3DH_ACCEL_DEV_NAME`, `LIS2DW12_ACCEL_DEV_NAME`, `SC7A20_ACCEL_DEV_NAME`, and `IIS328DQ_ACCEL_DEV_NAME` provide canonical names used for bus IDs, OF match data, and settings-table lookup.
- `st_accel_allocate_ring()` allocates the triggered buffer path when `CONFIG_IIO_BUFFER` is enabled; otherwise it is an inline no-op.
- `st_accel_trig_set_state()` is declared only with buffer support and is exposed through `ST_ACCEL_TRIGGER_SET_STATE`.
- The header includes `linux/iio/common/st_sensors.h`, tying all declarations to the ST common sensor framework.

## Control Flow

- Bus drivers resolve a device name from ID/firmware data and pass it to `st_accel_get_settings()` in the core file.
- `st_accel_common_probe()` calls `st_accel_allocate_ring()` regardless of build configuration; the header makes that safe with the no-op fallback.
- Trigger ops in the core use `ST_ACCEL_TRIGGER_SET_STATE`, which is either the real data-ready IRQ setter or `NULL`.

## Dependencies

- Linux types and the ST common IIO sensor abstraction.
- Conditional dependency on `CONFIG_IIO_BUFFER` for buffer allocation and trigger state support.

## Integration Points

- The I2C and SPI front ends share these names to keep bus match tables aligned with the common sensor settings table.
- The common core exports settings/probe functions separately, while this header provides the local accelerometer-specific declarations.
- Kconfig options that disable IIO buffer support still allow non-buffered accelerometer builds through the inline fallback.

## Risks

- Device-name strings are part of the settings lookup contract; a mismatch between this header, bus ID tables, and `st_accel_sensors_settings` causes probe failure.
- The no-op ring allocation path means a build without IIO buffer support will silently omit buffered capture even though the rest of the driver probes.
- `ST_ACCEL_TRIGGER_SET_STATE` becomes `NULL` without buffer support, so trigger setup must only use it in compatible configurations.

## Test/Build Signals

- Build signal: both buffer-enabled and buffer-disabled configurations should compile because the header provides alternate definitions.
- Probe signal: bus front ends should find matching settings for every device-name macro they advertise.
- Runtime signal: buffer-capable builds expose triggered-buffer behavior; non-buffer builds still expose direct raw/scale/frequency attributes.
