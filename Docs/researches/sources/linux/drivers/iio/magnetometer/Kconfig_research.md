# Research: sources/linux/drivers/iio/magnetometer/Kconfig

## Purpose
This Kconfig menu defines build-time configuration symbols for Linux IIO magnetometer and 3D magnetic-field sensor drivers. It controls which source files are compiled and which bus, regmap, IIO buffer, and trigger dependencies are selected.

## Important APIs/Data Structures
The key data is the set of `config` symbols: standalone device symbols such as `AF8133J`, `AK8974`, `AK8975`, `ALS31300`, `MAG3110`, `MMC35240`, `MMC5633`, and bus-wrapper/core pairs such as `BMC150_MAGN`, `BMC150_MAGN_I2C`, `BMC150_MAGN_SPI`, `SENSORS_HMC5843`, `SENSORS_HMC5843_I2C`, `SENSORS_HMC5843_SPI`, `SENSORS_RM3100`, `SENSORS_RM3100_I2C`, and `SENSORS_RM3100_SPI`. Hidden core symbols select common IIO buffer/trigger dependencies for shared implementations.

## Control Flow
Kconfig has no runtime flow. At configuration time, user-visible bus symbols select hidden core symbols and required helper libraries. Deprecated compatibility is represented by `AK09911`, which selects `AK8975` instead of building a separate driver.

## Dependencies
Dependencies encode required kernel subsystems: I2C, SPI/SPI_MASTER, I3C_OR_I2C, HID_SENSOR_HUB, SYSFS, GPIOLIB or COMPILE_TEST, REGMAP_I2C/SPI/I3C, IIO_BUFFER, IIO_TRIGGERED_BUFFER, and HID sensor common/trigger helpers.

## Integration Points
The symbols map directly to `drivers/iio/magnetometer/Makefile` object rules. They also set module names documented in help text, influencing `modprobe` names and distribution kernel module packaging.

## Risks
Shared-core symbols are hidden, so missing `select` statements in bus wrappers would silently omit needed objects. Some drivers select buffers and triggered buffers unconditionally while their runtime behavior may be optional. Help text and Makefile object names must stay synchronized when drivers are renamed or split.

## Test/Build Signals
Useful checks are `make olddefconfig`, `make menuconfig`, and targeted builds with each visible symbol as built-in and module. `COMPILE_TEST` configurations should cover GPIO-gated AK8975 variants, and all hidden-core users should be checked to ensure their selected common object is linked.
