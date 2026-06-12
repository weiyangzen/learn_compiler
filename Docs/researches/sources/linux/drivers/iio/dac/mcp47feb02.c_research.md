# Research: sources/linux/drivers/iio/dac/mcp47feb02.c

## Purpose
This file implements an I2C IIO driver for the Microchip MCP47FEBxx and MCP47FVBxx multi-channel DAC families. It supports 1/2/4/8 channels, 8/10/12-bit resolutions, optional EEPROM-backed devices, selectable references/gain, powerdown, labels, scale availability, and EEPROM store for FEB variants.

## Important APIs/Data Structures
`struct mcp47feb02_features` captures per-chip name, physical channel count, resolution, external VREF1 support, and EEPROM availability. `struct mcp47feb02_channel_data` caches per-channel reference mode, gain, powerdown state/mode, and DAC data. `struct mcp47feb02_data` stores chip features, regmap, active channel mask, labels, voltage-reference availability/buffering flags, scale lists, and mutex. Two regmap configs distinguish EEPROM-capable FEB devices from volatile-only FVB devices.

## Control Flow
Probe selects chip features, initializes the appropriate I2C regmap and IIO info table, parses firmware child nodes into active IIO channels and labels, initializes mutex, enables/reads `vdd`, optionally reads `vref` and `vref1`, reads current control registers, computes scale lists, and registers the IIO device. Raw reads/writes access the per-channel DAC register. Scale writes choose VDD, VREF/internal bandgap gain x1, or gain x2, update VREF control and gain registers, and cache the result. Powerdown writes update the powerdown register bits and cache. `store_eeprom` copies active DAC values and control registers to nonvolatile addresses after lock/status checks.

## Dependencies
The driver depends on I2C, regmap with MAPLE cache, regulators, firmware child nodes with `reg` and `label`, optional `microchip,vref-buffered` and `microchip,vref1-buffered` properties, mutex guards, IIO ext_info/enums, and PM callbacks.

## Integration Points
Many I2C IDs and OF compatibles map to feature records. Firmware chooses the subset of channels exposed to IIO. FEB devices expose `store_eeprom`; FVB devices omit it. IIO labels are read from firmware and returned through `read_label`.

## Risks
Firmware must provide at least one child channel and no more than the chip supports. Reference mismatches between volatile registers and firmware are logged but not automatically overwritten; users must write scale to change them. The resume path updates `MCP47FEB02_VREF_REG_ADDR` with a value derived from powerdown mode, which looks suspicious and should be validated against hardware intent. `vref1_uV` is only assigned inside the feature branch but later passed to scale initialization; non-VREF1 devices rely on that value not being used.

## Test/Build Signals
The module uses `module_i2c_driver(mcp47feb02_driver)`. Probe failures cover regmap setup, firmware parsing, regulators, control-register reads, scale initialization, and IIO registration. Runtime tests should cover FEB/FVB variants, active-channel subsets, raw/scale writes, scale availability for odd/even channels on 4+ channel chips, labels, powerdown modes, suspend/resume, and EEPROM store status polling.
