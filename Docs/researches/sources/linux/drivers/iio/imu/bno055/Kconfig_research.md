# Research: sources/linux/drivers/iio/imu/bno055/Kconfig

## Purpose
This Kconfig file defines build options for the Bosch BNO055 IIO driver core and its UART and I2C transports.

## Important APIs/Data Structures
- `BOSCH_BNO055` is a hidden tristate selected by bus-specific drivers and selects `IIO_BUFFER` and `IIO_TRIGGERED_BUFFER`.
- `BOSCH_BNO055_SERIAL` enables BNO055 over UART/serdev, depends on `SERIAL_DEV_BUS`, selects `REGMAP`, and selects the shared core.
- `BOSCH_BNO055_I2C` enables BNO055 over I2C, depends on `I2C`, selects `REGMAP_I2C`, and selects the shared core.

## Control Flow
There is no runtime control flow. The file controls which driver objects become buildable and ensures required IIO and regmap infrastructure is selected for each transport.

## Dependencies
- Serial support depends on the serdev bus and generic regmap.
- I2C support depends on I2C and the regmap-I2C helper.
- Both transports depend on the shared BNO055 core symbol through `select BOSCH_BNO055`.

## Integration Points
- The Makefile consumes these symbols to build `bno055.o`, `bno055_ser.o`, and `bno055_i2c.o`.
- The module names advertised in help text are `bno055_sl` for serial and `bno055_i2c` for I2C.

## Risks
- The hidden core has no prompt, so it is only enabled when a transport selects it.
- Serial builds require generic regmap rather than `REGMAP_I2C`; missing serdev support prevents UART-attached sensors from building.

## Test/Build Signals
- Build matrix should cover `CONFIG_BOSCH_BNO055_SERIAL=m/y` and `CONFIG_BOSCH_BNO055_I2C=m/y`.
- Kconfig resolution should select the shared core and IIO triggered-buffer infrastructure automatically.
