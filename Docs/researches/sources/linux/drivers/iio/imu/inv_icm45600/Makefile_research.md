# Research: sources/linux/drivers/iio/imu/inv_icm45600/Makefile

## Purpose
This Makefile maps ICM-456xx Kconfig symbols to the common driver object and the I2C, SPI, and I3C transport modules.

## Important APIs/data structures
- `obj-$(CONFIG_INV_ICM45600) += inv-icm45600.o` builds the common module.
- `inv-icm45600-y` combines `inv_icm45600_core.o`, `buffer.o`, `gyro.o`, and `accel.o`.
- Separate module objects are built for `CONFIG_INV_ICM45600_I2C`, `SPI`, and `I3C`.

## Control flow
There is no runtime control flow. Kbuild assembles the common module from core and sensor implementation files, then assembles each enabled transport module from its single bus source.

## Dependencies
It depends on Kconfig symbols defined in the same directory and on the source files named here. The object split assumes exported symbols from the common module are available to transport modules through the `IIO_ICM45600` namespace.

## Integration points
The Makefile is the build bridge between Kconfig and the Linux module loader. The bus modules call exported common probe/PM/chip-info symbols produced by `inv-icm45600.o`.

## Risks
Adding a new common source file without updating `inv-icm45600-y` can cause unresolved symbols or missing behavior. Adding a new transport requires both Kconfig and Makefile entries. The common module must be selected whenever a transport is selected.

## Test/build signals
Build validation is direct: enable each transport and confirm the expected `.ko` modules and common object are produced. Link-time namespace/import diagnostics catch missing exports or incorrect object membership.
