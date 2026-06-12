# Research: sources/linux/drivers/iio/imu/smi330/Makefile

## Purpose

This Makefile maps SMI330 Kconfig symbols to the driver object files built by kbuild. It keeps the shared IMU core separate from I2C and SPI transport wrappers.

## Important APIs/Data Structures

- `obj-$(CONFIG_SMI330) += smi330_core.o` builds the shared core.
- `obj-$(CONFIG_SMI330_I2C) += smi330_i2c.o` builds I2C support.
- `obj-$(CONFIG_SMI330_SPI) += smi330_spi.o` builds SPI support.

## Control Flow

- During kbuild, each enabled `CONFIG_*` symbol expands to either built-in or module object inclusion.
- The transport objects depend at link/load time on symbols exported by `smi330_core.o`, especially `smi330_core_probe` and `smi330_regmap_config`.

## Dependencies

- Kconfig symbols from the sibling `Kconfig`.
- Exported namespace `IIO_SMI330` in the core and `MODULE_IMPORT_NS()` in transport modules.
- Kernel module link logic for separate object modules.

## Integration Points

- Consumed by the parent IIO IMU Makefile when entering the `smi330` directory.
- Reflects the source split used by `smi330.h`, where transports share the regmap config and probe helper.

## Risks

- If a transport object is built without the core symbol available, namespace/export resolution will fail.
- There is no composite `smi330-y` module; each object is independently built according to its own symbol, so packaging must include the core module.

## Test/Build Signals

- Build signal: enabling core and both transports should compile three objects.
- Module signal: I2C and SPI modules should import `IIO_SMI330`.
- Link signal: unresolved `smi330_core_probe` or `smi330_regmap_config` indicates a core/transport config mismatch.
