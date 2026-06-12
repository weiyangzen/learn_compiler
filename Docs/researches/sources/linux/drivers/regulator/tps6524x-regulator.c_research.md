# Research: sources/linux/drivers/regulator/tps6524x-regulator.c

## Purpose
This file implements an SPI regulator driver for the TPS6524x PMIC. It exposes three DCDC regulators, two LDOs, USB, and LCD supplies, with custom SPI register transactions, voltage tables, enable fields, and current-limit selection.

## Important APIs and Data Structures
- `struct field` describes register, shift, and mask for enable, voltage, or current-limit fields.
- `struct supply_info` stores a rail name, voltage table, current-limit table, and field descriptors.
- `struct tps6524x` stores the SPI device, mutex, and dynamically populated regulator descriptors.
- `__read_reg()`, `__write_reg()`, and `rmw_protect()` implement the PMIC's nonstandard SPI protocol and write-enable sequence.
- `regulator_ops` provides custom enable, disable, status, voltage selector, and current-limit callbacks.

## Control Flow
Probe requires regulator platform data, allocates driver state, initializes the SPI device data and mutex, and loops over the seven supplies. Each loop creates a descriptor from `supply_info`, advances the init-data pointer, and registers the regulator.

All runtime register access is protected by a mutex. Reads and writes construct three-part SPI messages with unusual 12-bit command, 16-bit data, and 4-bit status phases. Protected writes set `REG_WRITE_ENABLE`, perform read-modify-write, then clear write enable.

Voltage selection writes a raw selector field unless the rail is fixed. Current-limit selection chooses the highest supported current within the requested range and writes the current-limit selector field.

## Dependencies
- SPI subsystem and regulator framework.
- Board platform data is mandatory; there is no OF parsing path in this file.
- The PMIC SPI protocol status bits must report valid clock/write state.

## Integration Points
- SPI driver name and alias are `tps6524x`.
- Regulator names are generated from `supply_info`: `DCDC1`, `DCDC2`, `DCDC3`, `LDO1`, `LDO2`, `USB`, and `LCD`.
- Platform data must provide one `regulator_init_data` entry per supply in the same order.

## Risks
- No device-tree support means modern systems must provide platform data or this driver will fail probe.
- The custom SPI protocol depends on `bits_per_word` values of 12, 16, and 4; controller support must be verified.
- `rmw_protect()` does not guarantee write-enable clearing if the protected RMW fails before the final write path.
- Fixed supplies reject `set_voltage_sel()` and return fixed current limits, so consumers must tolerate limited controls.

## Test and Build Signals
- Build with SPI and regulator support.
- Probe testing requires platform data with seven init-data entries.
- SPI bus tests should verify read/write status handling and write-enable sequencing.
- Runtime tests should set voltage on adjustable DCDC/LDO rails and current limit on LDO/USB rails.
