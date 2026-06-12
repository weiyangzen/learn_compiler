# Research: sources/linux/drivers/misc/amd-sbi/Kconfig

## Purpose
Defines configuration options for AMD Side Band RMI over I2C/I3C and optional hwmon exposure.

## Important APIs/Data Structures
`CONFIG_AMD_SBRMI_I2C` is a tristate driver option depending on `I3C_OR_I2C` and ARM, ARM64, or compile testing. It selects `REGMAP_I2C` and conditionally `REGMAP_I3C`. `CONFIG_AMD_SBRMI_HWMON` enables power-monitoring sysfs through hwmon when HWMON is available.

## Control Flow
There is no runtime flow. Build-time selection determines whether the bus/core driver and optional hwmon object are compiled.

## Dependencies
Depends on I2C or I3C support, ARM-family or compile-test builds, regmap backends, and HWMON for the optional sensor interface.

## Integration Points
Feeds `amd-sbi/Makefile`, which links `rmi-i2c.o`, `rmi-core.o`, and optionally `rmi-hwmon.o` into `sbrmi-i2c.o`.

## Risks
The option name is I2C-oriented even though the implementation also registers an I3C driver. The hwmon dependency prevents built-in driver plus modular HWMON combinations that would otherwise fail link ordering.

## Test/Build Signals
Expected build outputs are `sbrmi-i2c.ko` for module builds and additional hwmon symbols when `CONFIG_AMD_SBRMI_HWMON=y`. Kconfig tests should cover I2C-only, I3C-enabled, and hwmon-disabled configurations.
