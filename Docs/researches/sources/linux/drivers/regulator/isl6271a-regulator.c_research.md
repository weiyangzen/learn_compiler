# Research: sources/linux/drivers/regulator/isl6271a-regulator.c

## Purpose
This I2C driver supports the Intersil ISL6271A regulator chip. It exposes one programmable core buck regulator and two fixed LDO outputs through the regulator framework.

## Important APIs/Data Structures
`struct isl_pmic` stores the I2C client and mutex. `isl_rd[]` defines three descriptors: `"Core Buck"` with 16 linear selectors from 850 mV in 50 mV steps, and fixed `"LDO1"`/`"LDO2"` at 1.1 V and 1.3 V. `isl_core_ops` implements get/set selector over SMBus byte operations; fixed ops only list voltage.

## Control Flow
Probe checks SMBus byte-data support, allocates `isl_pmic`, initializes the mutex, and registers three regulators. Only the core buck gets platform init data. Voltage get reads one byte from the device; voltage set writes the selector byte; both are serialized with `pmic->mtx`.

## Dependencies
The file depends on I2C/SMBus support, platform regulator init data, regulator core helpers for linear mapping, and the I2C device ID `"isl6271a"`.

## Integration Points
It registers at `subsys_initcall`, making regulators available early. Board files provide platform data and constraints. The driver does not use regmap or device tree matching in this file.

## Risks
The chip offers no register-addressed selector interface in this driver; a raw SMBus byte is the voltage command. `get_voltage_sel()` returns a negative SMBus error directly but otherwise trusts the byte as a selector. There are no enable/disable operations.

## Test/Build Signals
Build signals are I2C and regulator framework availability. Runtime validation should check all three regulators register, selector writes produce expected core voltage, fixed LDOs list only one voltage, mutex serialization works, and adapters without SMBus byte-data support fail probe with `-EIO`.
