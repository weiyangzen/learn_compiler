# Research: sources/linux/drivers/iio/filter/Kconfig

## Purpose
This Kconfig file defines the IIO filter-driver menu and the ADMV8818 digitally tunable high-pass/low-pass filter option.

## Important APIs and Data Structures
The key symbol is `ADMV8818`, a tristate option. It depends on `SPI`, `COMMON_CLK`, and `64BIT`, and selects `REGMAP_SPI`.

## Control Flow
When users enable `ADMV8818`, Kconfig makes the driver buildable as built-in or module. The help text documents the supported 2 GHz to 18 GHz filter and module name.

## Dependencies
Dependencies mirror the driver's implementation: SPI bus access, common-clock support for optional auto mode, 64-bit arithmetic for frequency calculations, and SPI regmap.

## Integration Points
The symbol is consumed by the filter Makefile to build `admv8818.o`. It also controls availability of the driver for OF-compatible `adi,admv8818` devices.

## Risks
The help text contains a typo in "module" as "modiule"; this is cosmetic. The `64BIT` dependency is important because the driver uses 64-bit frequency ranges heavily.

## Test/Build Signals
Build checks should verify `CONFIG_ADMV8818=m` produces the `admv8818` module and pulls in regmap SPI support. Configuration without SPI, common clock, or 64-bit support should not offer the option.
