# Research: sources/linux/drivers/iio/multiplexer/Makefile

## Purpose
Maps the IIO multiplexer Kconfig option to its object file.

## Important APIs/Data Structures
The only build rule is `obj-$(CONFIG_IIO_MUX) += iio-mux.o`.

## Control Flow
No runtime control flow. Kbuild includes `iio-mux.o` when `CONFIG_IIO_MUX` is enabled.

## Dependencies
Depends on Kbuild and the Kconfig symbol defined in the same directory.

## Integration Points
Connects `sources/linux/drivers/iio/multiplexer/iio-mux.c` to kernel/module builds.

## Risks
Any new multiplexer driver must be added consistently with Kconfig. The file notes entries should stay alphabetically ordered.

## Test/Build Signals
Build output should include `iio-mux.o` for `CONFIG_IIO_MUX=y` or `iio-mux.ko` for module builds.
