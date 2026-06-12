# Research: sources/linux/drivers/iio/multiplexer/Kconfig

## Purpose
Defines the Kconfig menu and option for IIO multiplexer support.

## Important APIs/Data Structures
The key symbol is `CONFIG_IIO_MUX`, a tristate option named "IIO multiplexer driver". It selects `MULTIPLEXER`.

## Control Flow
There is no runtime flow. Build configuration presents a "Multiplexers" menu and enables compilation of the mux driver when the option is set.

## Dependencies
Depends implicitly on the IIO menu context and selects the generic Linux multiplexer subsystem.

## Integration Points
Feeds the local Makefile through `obj-$(CONFIG_IIO_MUX) += iio-mux.o`.

## Risks
Selecting `MULTIPLEXER` is required because `iio-mux.c` calls mux consumer APIs. The menu comment asks for alphabetical ordering when adding entries.

## Test/Build Signals
`CONFIG_IIO_MUX=y` should build the driver in-kernel; `m` should produce module `iio-mux`.
