# Research: sources/linux/drivers/regulator/max77675-regulator.c

## Purpose
This I2C driver manages the MAX77675 SIMO regulator PMIC, exposing four SBB regulators and applying extensive chip-level configuration for FPS slots, global enable behavior, debounce, manual reset, latency, drive strength, DVS slew, and startup fault reporting.

## Important APIs/data structures
`enum max77675_regulator_id` indexes SBB0-SBB3. `struct max77675_regulator_sbb_setting` stores per-SBB DT choices such as FPS slot and fixed slew. `struct max77675_config` stores global DT-derived PMIC settings. `struct max77675_regulator` owns the regmap, config, and per-rail settings. `max77675_regulators[]` defines four voltage descriptors with selector masks, enable masks, active discharge, and `max77675_regulator_ops`.

## Control flow
`max77675_regulator_probe()` initializes regmap, parses global and per-regulator OF settings, reads startup event flags, applies chip configuration, initializes each regulator's FPS/slew configuration, then registers all SBB regulators. Parsing helpers translate string/numeric properties like `adi,en-mode`, `adi,fps-slot`, `reset-time-sec`, `input-debounce`, and `adi,drv-sbb-strength` into register field values. `max77675_get_error_flags()` maps global interrupt bits to regulator error flags.

## Dependencies
The driver depends on I2C, regmap with volatile register handling, OF property parsing, and regulator core error flag/active-discharge/voltage helpers.

## Integration points
It binds to `adi,max77675`/`max77675` and expects regulator child nodes named for the four SBB rails. It surfaces hardware error state through the regulator error flag API rather than through a separate interrupt handler.

## Risks
Many DT properties directly alter global power behavior; invalid or mismatched values can change reset, debounce, or sequencing semantics. The file contains duplicated `MAX77675_STAT_STAT_EN_BIT` definitions and numerous hand-coded masks, so register-field maintenance should be reviewed carefully. Event flags are read during probe but no IRQ handler is established in this file.

## Test/build signals
Build with I2C/regmap/regulator and OF support. Runtime checks should include successful config parsing, register updates for each global property, four SBB registrations, readable startup fault logs, and correct regulator error flags when status bits are set.
