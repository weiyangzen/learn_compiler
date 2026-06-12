# Research: sources/linux/drivers/regulator/max20086-regulator.c

## Purpose
This driver exposes MAX20086-MAX20089 camera power protector outputs as fixed-voltage regulator switches. The chip variants differ primarily by device ID and number of available outputs, from two to four protected OUT rails.

## Important APIs/data structures
`struct max20086_chip_info` binds expected chip ID and output count. `struct max20086_regulator` stores per-output OF/init-data/descriptor state, while `struct max20086` owns the regmap, optional enable GPIO, chip info, and output array. `max20086_regulators[]` uses `MAX20086_REGULATOR_DESC()` descriptors with regmap enable/disable ops against `MAX20086_REG_CONFIG`.

## Control flow
`max20086_i2c_probe()` allocates state, gets match data, initializes an 8-bit regmap, parses child regulator DT nodes, detects the ID register, configures the global enable GPIO based on boot-on constraints, disables all interrupts by writing the mask register, and registers each present output. `max20086_parse_regulators_dt()` matches `OUT1`-`OUT4` under a `regulators` node and records whether any rail must be active at boot.

## Dependencies
The driver depends on I2C, regmap, gpiod, regulator core, and OF regulator parsing. The regmap marks only mask and config registers writeable and does not cache registers.

## Integration points
It binds through I2C/OF match tables for `maxim,max20086` through `maxim,max20089`. Each regulator uses supply name `in` and optional shared `enable` GPIO via `config.ena_gpiod`.

## Risks
The probe fails if no `regulators` child exists, so board DT must describe rails even for simple switch use. The detected ID must match the compatible/match data. Interrupts are globally masked; this file does not surface fault/status registers to consumers.

## Test/build signals
Build coverage should include `CONFIG_REGULATOR`, `CONFIG_I2C`, GPIO, and OF regulator support. Runtime signals are successful ID read, no "Invalid device ID" error, and registration of the expected number of OUT regulators.
