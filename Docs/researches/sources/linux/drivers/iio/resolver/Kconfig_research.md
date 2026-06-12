# Research: sources/linux/drivers/iio/resolver/Kconfig

## Purpose
This Kconfig file declares the resolver-to-digital converter driver menu and exposes build options for Analog Devices AD2S90, AD2S1200/AD2S1205, and AD2S1210 drivers.

## Important APIs/Data Structures
The important symbols are `CONFIG_AD2S90`, `CONFIG_AD2S1200`, and `CONFIG_AD2S1210`. Each is a tristate option, allowing built-in, module, or disabled builds. The help text documents the module names expected by the corresponding Makefile.

## Control Flow
Kconfig does not execute runtime control flow. Its selection flow is menu driven: enabling a symbol makes the matching object eligible for compilation if dependencies are satisfied.

## Dependencies
All three drivers depend on `SPI`. `AD2S1200` also depends on `GPIOLIB || COMPILE_TEST`. `AD2S1210` depends on `COMMON_CLK` and `GPIOLIB || COMPILE_TEST`, and selects `REGMAP`, `IIO_BUFFER`, and `IIO_TRIGGERED_BUFFER`.

## Integration Points
The file integrates with the IIO Kconfig hierarchy under the "Resolver to digital converters" menu and with `drivers/iio/resolver/Makefile`, which consumes these symbols to build `ad2s90.o`, `ad2s1200.o`, and `ad2s1210.o`.

## Risks
Dependency omissions here become build failures in allmodconfig or COMPILE_TEST scenarios. `AD2S1210` has richer runtime dependencies and correctly selects regmap and buffer support; similar future drivers need matching Kconfig select/depend coverage.

## Test/Build Signals
Configuration tests should verify each symbol can be selected as `m` or `y` with its dependencies. Build signals are module outputs named `ad2s90`, `ad2s1200`, and `ad2s1210`; dependency pruning should hide unavailable options when SPI, GPIO, or COMMON_CLK support is absent.
