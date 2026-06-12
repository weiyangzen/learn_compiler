# Research: sources/linux/drivers/regulator/rt5190a-regulator.c

## Purpose
This file implements an I2C regulator driver for the Richtek RT5190A. It exposes five rails: fixed buck1, adjustable buck2 and buck3, fixed buck4, and a fixed LDO, with protection mode configuration and optional interrupt-driven fault notifications.

## Important APIs/Data Structures
- `struct rt5190a_priv` stores the device, regmap, dynamic descriptors, and registered regulator devices.
- `rt5190a_fillin_regulator_desc()` constructs descriptors by rail ID, separating fixed and ranged bucks.
- `rt5190a_regulator_match[]` maps child names `buck1` through `ldo` for OF parsing.
- `rt5190a_irq_handler()` reads and write-clears a 32-bit event field, then notifies over-voltage, under-voltage, and over-temperature events.
- `rt5190a_init_patch[]` applies device initialization defaults through `regmap_register_patch()`.

## Control Flow
Probe creates regmap, checks the manufacture register, applies initialization patch and optional mute setting, parses regulator DT constraints, registers all five regulators, and conditionally registers an IRQ handler when `i2c->irq` is nonzero. During DT parsing, fixed rails require equal min/max constraints and set `fixed_uV`; each rail can set `richtek,latchup-enable`, which changes protection mode from default hiccup.

## Dependencies
The driver depends on I2C, regmap raw reads/writes, OF regulator matching, Richtek DT binding constants for operation modes, interrupts, and the regulator core.

## Integration Points
The compatible is `richtek,rt5190a`. Board DT should provide a `regulators` child with `buck1`, `buck2`, `buck3`, `buck4`, and `ldo`. Optional `richtek,mute-enable` and per-rail `richtek,latchup-enable` properties affect device behavior.

## Risks
`rt5190a_fixed_buck_get_mode()` returns a raw negative error as an unsigned mode value on regmap failure, which may not map cleanly to `REGULATOR_MODE_INVALID`. Device ID check expects manufacture raw read to return zero; any revision encoding could fail probe. Fixed regulators reject variable constraints. IRQ event bit decoding uses rail ID masks shifted from grouped fields and needs hardware bit layout to stay aligned.

## Test/Build Signals
Build with I2C, regmap, IRQ, OF regulator, and regulator support. Runtime tests should confirm device ID validation, init patch writes, mute property handling, fixed-voltage constraint validation, buck2/buck3 voltage programming, latchup/hiccup configuration, and optional IRQ notification behavior.
