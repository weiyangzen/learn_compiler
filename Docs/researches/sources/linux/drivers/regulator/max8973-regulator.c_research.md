# Research: sources/linux/drivers/regulator/max8973-regulator.c

## Purpose
This I2C driver supports MAX8973 and MAX77621 buck regulators. It provides voltage selection, optional DVS GPIO switching between VOUT registers, mode/current-limit control, board-specific control flags, and thermal-zone support for MAX77621.

## Important APIs/data structures
`struct max8973_chip` stores regmap, descriptor, ops copy, DVS/enable GPIO state, current VOUT register, LRU VOUT mapping, chip ID, IRQ, and thermal zone. `max8973_dcdc_ops` implements voltage, mode, current-limit, ramp, and enable callbacks with variant-specific mutation during probe. Platform data/DT control flags configure remote sense, falling slew, active discharge, bias, frequency shift, ETR, and inductor settings.

## Control flow
`max8973_probe()` obtains platform data or parses DT, gets optional DVS GPIO, initializes regmap, identifies the chip, builds the descriptor, configures DVS or fixed VOUT operation, selects enable handling for MAX8973 vs MAX77621, calls `max8973_init_dcdc()` to program CONTROL1/CONTROL2, registers the regulator, and initializes the thermal zone. Voltage selection can pick a VOUT register via LRU logic when DVS GPIOs are available.

## Dependencies
The driver depends on I2C, regmap, GPIO descriptors, regulator core, OF/platform data, IRQ helpers, and the thermal framework.

## Integration points
It binds to OF compatibles `maxim,max8973` and `maxim,max77621` and I2C IDs of the same names. MAX77621 additionally registers a thermal zone and optional threaded IRQ to update it.

## Risks
DVS behavior depends on correct GPIO wiring and LRU VOUT state. External enable handling differs by chip and board constraints, so enable GPIO lifecycle is delicate. Thermal support is MAX77621-only, and failures in thermal registration currently fail probe after regulator setup steps.

## Test/build signals
Build with I2C/regmap/GPIO/regulator and thermal support. Runtime checks should include chip ID read, CONTROL1/CONTROL2 programming from DT flags, regulator registration, DVS voltage switching, current-limit behavior on MAX77621, and thermal updates on IRQ.
