# Research: sources/linux/drivers/power/supply/ltc2941-battery-gauge.c

## Purpose
This file implements an I2C battery gas-gauge driver for LTC2941, LTC2942, LTC2943, and LTC2944 devices. It exposes accumulated charge, charge thresholds, voltage, current, and temperature depending on chip capability.

## Important APIs and Data Structures
`struct ltc294x_info` stores the I2C client, power supply and descriptor, delayed work, chip ID, last charge register value, sense resistor value, and computed `Qlsb` charge quantum.

Register helpers `ltc294x_read_regs()` and `ltc294x_write_regs()` perform multi-byte I2C transfers. Conversion helpers map raw charge-register values to microamp-hours and back. The property set is shortened per chip: LTC2941 lacks voltage/current/temperature support; LTC2942 lacks current; LTC2943/2944 expose all listed properties.

Writable properties are `CHARGE_FULL`, `CHARGE_EMPTY`, and `CHARGE_NOW`.

## Control Flow
`ltc294x_i2c_probe()` allocates state, reads OF match data, names the supply from the DT node name, reads required `lltc,resistor-sense` and optional `lltc,prescaler-exponent`, computes `Qlsb`, distinguishes LTC2941 from LTC2942 by status bit when needed, fills the descriptor, initializes delayed work, resets/configures the chip, registers the power supply, and starts polling.

`ltc294x_work()` periodically reads the accumulated-charge register and emits `power_supply_changed()` when it differs from the cached value. Shutdown disables continuous ADC conversion on devices with ADCs to reduce battery drain. Suspend cancels work and resume restarts it.

## Dependencies
The driver depends on I2C transfers, OF properties, devm delayed work helpers, power-supply APIs, and optional PM sleep hooks.

## Integration Points
OF compatibles and I2C IDs cover `"lltc,ltc2941"` through `"lltc,ltc2944"`. Source-local registration uses `module_i2c_driver(ltc294x_driver)`.

## Risks
`lltc,resistor-sense` is required and may be negative to represent reversed sense wiring; incorrect values corrupt all charge/current scaling. Charge-setting code temporarily shuts down the analog section, so failed writes must restore control state. The polling interval is fixed at 10 seconds, so change notification granularity is limited.

## Test and Build Signals
Build signals visible in this source are `module_i2c_driver()`, I2C/OF device tables, optional PM ops, and module metadata. Runtime signals include correct chip identification, successful control-register reset, periodic charge-change uevents, writable threshold properties, and ADC shutdown on system shutdown. No source-local tests are present.
