# Research: sources/linux/drivers/iio/common/st_sensors/Makefile

## Purpose
Maps ST common sensor Kconfig symbols to build objects and composes the shared `st_sensors` module from core, optional buffer, and optional trigger helpers.

## Important APIs/Data Structures
- `obj-$(CONFIG_IIO_ST_SENSORS_I2C)` builds `st_sensors_i2c.o`.
- `obj-$(CONFIG_IIO_ST_SENSORS_SPI)` builds `st_sensors_spi.o`.
- `obj-$(CONFIG_IIO_ST_SENSORS_CORE)` builds `st_sensors.o`.
- `st_sensors-y` includes `st_sensors_core.o`.
- `st_sensors-$(CONFIG_IIO_BUFFER)` adds `st_sensors_buffer.o`.
- `st_sensors-$(CONFIG_IIO_TRIGGER)` adds `st_sensors_trigger.o`.

## Control Flow
There is no runtime flow. Kbuild evaluates config symbols and links the appropriate object files.

## Dependencies
Depends on Kbuild, `CONFIG_IIO_BUFFER`, `CONFIG_IIO_TRIGGER`, and the ST common Kconfig symbols.

## Integration Points
Concrete ST sensor drivers that select common helper symbols receive the appropriate shared implementation objects. Optional IIO buffer and trigger support is compiled only when the corresponding IIO framework options are enabled.

## Risks
If a consumer expects trigger or buffer helpers but the matching IIO config is disabled, the composite module will not include those symbols. Object ordering keeps core first, which is important for shared helper availability during linkage.

## Test/Build Signals
Build validation is object inclusion under the expected config matrix: core-only, core plus buffer, core plus trigger, and bus helper modules.
