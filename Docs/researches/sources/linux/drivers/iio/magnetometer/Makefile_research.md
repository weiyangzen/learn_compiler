# Research: sources/linux/drivers/iio/magnetometer/Makefile

## Purpose
This Makefile maps magnetometer Kconfig symbols to kernel objects. It is the build glue that turns enabled IIO magnetometer driver options into compiled modules or built-in objects.

## Important APIs/Data Structures
The important structures are `obj-$(CONFIG_...)` assignments. Single-file drivers map directly, such as `CONFIG_AF8133J += af8133j.o`, while shared implementations are split into core and bus objects: `bmc150_magn.o` plus I2C/SPI wrappers, `hmc5843_core.o` plus I2C/SPI wrappers, and `rm3100-core.o` plus I2C/SPI wrappers. The ST magnetometer driver uses a composite object, `st_magn-y := st_magn_core.o`, with `st_magn_buffer.o` included when `CONFIG_IIO_BUFFER` is enabled.

## Control Flow
There is no runtime control flow. Build-time selection follows Kconfig values: visible bus symbols build transport wrappers, while hidden core symbols build common logic selected by those wrappers.

## Dependencies
The file depends on Kbuild conventions, the magnetometer Kconfig symbols, and source/object naming consistency. It assumes Kconfig has already selected regmap, IIO buffer, and bus dependencies needed by each object.

## Integration Points
This Makefile integrates the listed drivers into the Linux kernel build under `drivers/iio/magnetometer`. Module names follow object names, such as `af8133j`, `ak8974`, `bmc150_magn_i2c`, `hmc5843_core`, and `rm3100-i2c`.

## Risks
Object naming mismatches break module builds even when Kconfig is correct. Shared core modules must be built whenever a wrapper references exported symbols; missing or incorrect `select` wiring causes unresolved symbols. Alphabetical-order comments imply a maintenance rule but not all blank-line groupings strictly enforce it.

## Test/Build Signals
The primary signal is successful `make M=drivers/iio/magnetometer` with representative configs enabling each symbol as `m` and `y`. Shared-driver tests should ensure core and transport objects are linked together and namespace imports match the exported symbols.
