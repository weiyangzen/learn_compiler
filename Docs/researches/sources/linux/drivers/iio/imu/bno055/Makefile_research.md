# Research: sources/linux/drivers/iio/imu/bno055/Makefile

## Purpose
This Makefile maps BNO055 Kconfig symbols to the shared core, serial transport, optional trace support, and I2C transport objects.

## Important APIs/Data Structures
- `obj-$(CONFIG_BOSCH_BNO055) += bno055.o` builds the shared IIO core.
- `obj-$(CONFIG_BOSCH_BNO055_SERIAL) += bno055_ser.o` builds the serdev transport aggregate.
- `bno055_ser-y := bno055_ser_core.o` makes the serial core mandatory for the serial module.
- `bno055_ser-$(CONFIG_TRACING) += bno055_ser_trace.o` adds tracepoint definitions only when tracing is enabled.
- `CFLAGS_bno055_ser_trace.o := -I$(src)` lets `define_trace.h` locate the local trace header.
- `obj-$(CONFIG_BOSCH_BNO055_I2C) += bno055_i2c.o` builds the I2C transport.

## Control Flow
There is no runtime flow. Build-time composition determines whether the core, UART wrapper, tracepoint provider, and I2C wrapper are compiled.

## Dependencies
- Driven by `BOSCH_BNO055`, `BOSCH_BNO055_SERIAL`, `BOSCH_BNO055_I2C`, and `CONFIG_TRACING`.
- The serial trace object depends on the local trace header path being visible during trace generation.

## Integration Points
- Produces the modules selected by `Kconfig`.
- Keeps serial tracepoints in the serial module only when tracing support exists.

## Risks
- Missing the local include flag would break trace header discovery.
- The serial aggregate must include trace definitions when tracepoints are declared, otherwise tracepoint references from `bno055_ser_core.c` would not link under tracing builds.

## Test/Build Signals
- Useful builds include BNO055 core alone through either transport, serial with `CONFIG_TRACING=y`, serial without tracing, and I2C-only builds.
