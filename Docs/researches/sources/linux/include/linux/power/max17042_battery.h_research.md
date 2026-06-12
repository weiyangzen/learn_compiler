# Research: sources/linux/include/linux/power/max17042_battery.h

## Purpose
Defines register maps, chip IDs, characterization data, and platform data for Maxim MAX17042/MAX17047/MAX17050/MAX17055/MAX77759 fuel-gauge devices.

## Important APIs/data structures
Register enums list common MAX17042 registers plus MAX17055, MAX17047, and MAX77759-specific addresses. `enum max170xx_chip_type` identifies supported gauge variants. `struct max17042_reg_data` stores one register write. `struct max17042_config_data` contains current-sense, ADC calibration, alert thresholds, application data, model-gauge parameters, and a 48-word characterization table. `struct max17042_platform_data` carries init arrays, config data, POR/current-sense flags, sense resistor, voltage limits, and temperature limits.

## Control flow
The driver selects a chip register set, optionally applies initialization writes and POR app-note configuration, loads characterization/config data, and reports measurements through power-supply properties.

## Dependencies
Uses kernel integer types and battery concepts from power-supply integration in the driver. The packed config structure implies exact binary layout expectations.

## Integration points
Feeds Maxim fuel-gauge drivers, MFD subdevice users, board files, and power-supply battery information.

## Risks
Register constants are hardware-specific; wrong chip selection or init data can corrupt gauge configuration. Sense resistor and voltage/temperature defaults directly affect capacity/current calculations. The comment typo in `num_init_data` is harmless but signals manual platform-data care is needed.

## Test/build signals
Build fuel-gauge driver variants. Runtime signals include successful chip detection, sane SOC/voltage/current readings, alert threshold behavior, and no failed register writes during init.
