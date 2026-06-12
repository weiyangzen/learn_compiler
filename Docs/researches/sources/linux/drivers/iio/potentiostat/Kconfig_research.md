# Research: sources/linux/drivers/iio/potentiostat/Kconfig

## Purpose
Defines the Digital potentiostats Kconfig menu and the TI LMP91000 potentiostat option.

## Important APIs/Data Structures
The key symbol is `CONFIG_LMP91000`, a tristate option depending on I2C and selecting `REGMAP_I2C`, `IIO_BUFFER`, `IIO_BUFFER_CB`, and `IIO_TRIGGERED_BUFFER`.

## Control Flow
No runtime flow. The configuration determines whether the LMP91000 driver is built.

## Dependencies
Requires I2C and selects regmap plus IIO buffer infrastructure needed by the implementation outside this work item.

## Integration Points
The local Makefile maps `CONFIG_LMP91000` to `lmp91000.o`.

## Risks
Help text says the module will be called `lmp91000` without a trailing period. Any change to the implementation's buffer model must be reflected in selected dependencies.

## Test/Build Signals
Set `CONFIG_LMP91000=m` and verify `lmp91000.ko` builds with selected buffer and regmap dependencies.
