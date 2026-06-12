# Research: sources/linux/drivers/iio/potentiometer/Kconfig

## Purpose
Defines the Digital potentiometers Kconfig menu and build options for supported IIO potentiometer drivers.

## Important APIs/Data Structures
Symbols include `AD5110`, `AD5272`, `DS1803`, `MAX5432`, `MAX5481`, `MAX5487`, `MCP4018`, `MCP4131`, `MCP4531`, `MCP41010`, `TPL0102`, and `X9250`. Each is tristate and declares I2C or SPI dependencies as appropriate; `TPL0102` selects `REGMAP_I2C`.

## Control Flow
No runtime flow. The file controls which potentiometer drivers are offered and compiled.

## Dependencies
Most I2C drivers depend on `I2C`; SPI drivers depend on `SPI`; TPL0102 additionally selects regmap I2C support.

## Integration Points
The local Makefile maps each symbol to its corresponding object file.

## Risks
The file covers many related chip families, so adding variants requires updating both Kconfig help text and the implementation match tables. Ordering guidance requests alphabetical entries, though the current symbol order places `MCP41010` after `MCP4531`.

## Test/Build Signals
Build each symbol as `m` to verify module names listed in help text and Makefile output match.
