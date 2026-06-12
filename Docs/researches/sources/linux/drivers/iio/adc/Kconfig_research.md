# Research: sources/linux/drivers/iio/adc/Kconfig

## Purpose

This file defines the Kconfig menu and build-time dependency graph for IIO analog-to-digital converter drivers. In this subset it is the configuration authority for `88PM886_GPADC`, `AB8500_GPADC`, `AD4000`, and the broader ADC driver list.

## Important APIs/Data Structures

- The top-level `menu "Analog to digital converters"` groups ADC driver options.
- `config 88PM886_GPADC` is a tristate option depending on `MFD_88PM886_PMIC`, defaulting to that parent PMIC option, and documenting module name `88pm886-gpadc`.
- `config AB8500_GPADC` is a bool option depending on `AB8500_CORE` and `REGULATOR_AB8500`, defaulting to `y`.
- `config AD4000` is a tristate SPI ADC option selecting `IIO_BUFFER`, `IIO_BUFFER_DMAENGINE`, `IIO_TRIGGERED_BUFFER`, and `SPI_OFFLOAD`.
- Helper options such as `IIO_ADC_HELPER` and `AD_SIGMA_DELTA` provide shared build symbols for other ADC drivers.

## Control Flow

- Kconfig evaluation exposes options based on dependencies, applies defaults, and selects lower-level IIO/SPI buffer support where required.
- Selected symbols feed the ADC Makefile's `obj-$(CONFIG_...)` entries to include or omit driver objects.
- Help text documents module names and, for AD4000, recommended companion SPI offload controller/trigger options.

## Dependencies

- Depends on the surrounding kernel Kconfig system and IIO subsystem menu structure.
- Encodes dependencies on SPI, PMIC MFD support, AB8500 regulator/core support, GPIO/PWM/I3C/regmap support for other ADCs, and IIO buffering infrastructure.

## Integration Points

- The local Makefile consumes these symbols to compile `88pm886-gpadc.o`, `ab8500-gpadc.o`, and `ad4000.o`.
- Platform integrators use this file to select the drivers needed by board firmware or MFD children.
- Selected buffer/offload symbols ensure driver source files have the IIO buffer APIs they use.

## Risks

- Incorrect dependencies can allow impossible builds or hide valid hardware support.
- `select` can force subsystems on without exposing all runtime hardware requirements, especially for SPI offload paths.
- The file requests alphabetical ordering; adding entries out of order increases maintenance friction and merge conflicts.
- `AB8500_GPADC` is built-in bool rather than tristate, so module assumptions would be wrong for that driver.

## Test/Build Signals

- Build signal: enabling `CONFIG_88PM886_GPADC`, `CONFIG_AB8500_GPADC`, or `CONFIG_AD4000` causes the matching Makefile object to be built.
- Configuration signal: `make oldconfig` or menuconfig should show options only when dependencies are satisfied.
- Dependency signal: AD4000 builds with triggered buffer, DMA-engine buffer, and SPI offload symbols selected.
- Regression signal: unmet dependency or missing symbol errors in ADC driver builds usually point back to this file.
