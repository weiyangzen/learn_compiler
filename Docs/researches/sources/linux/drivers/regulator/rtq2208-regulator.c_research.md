# Research: sources/linux/drivers/regulator/rtq2208-regulator.c

## Purpose
This file implements an I2C regulator driver for the Richtek RTQ2208. It dynamically determines which buck phases and LDO configurations are present, registers only those regulators, supports buck modes/ramp/suspend controls, supports fixed or adjustable LDOs, and reports UV/OV/thermal events through IRQ notifications.

## Important APIs/Data Structures
- `struct rtq2208_regulator_desc` embeds a regulator descriptor and adds MTP, mode, and suspend metadata.
- `struct rtq2208_rdev_map` maps hardware regulator indices to registered regulator devices for IRQ reporting.
- `rtq2208_regulator_check()` enters a hidden page, reads buck phase and LDO configuration, builds the used-regulator table, computes fixed LDO voltages, and prepares IRQ masks.
- `rtq2208_init_regulator_desc()` builds buck or LDO descriptors from hardware index, MTP selector, and fixed-LDO state.
- `rtq2208_irq_handler()` bulk reads and clears buck/general IRQ registers and calls regulator notifiers.

## Control Flow
Probe allocates the rdev map, initializes regmap, calls `rtq2208_regulator_check()` to discover active hardware, parses descriptor data for the discovered regulators, registers each descriptor, stores each `rdev` by hardware index, initializes IRQ masks, and requests a threaded IRQ. Buck descriptors expose voltage ranges, mode, ramp delay, active discharge, and suspend mode/enable. LDO descriptors are either fixed-voltage or two-value table regulators depending on hidden configuration.

## Dependencies
The driver depends on I2C, regmap bulk access, bitfield helpers, OF regulator matching, regulator machine constraints, IRQ support, and regulator core.

## Integration Points
The compatible is `richtek,rtq2208`. Regulator child names are hardware names such as `buck-b`, `buck-c`, `buck-d`, `buck-a`, `buck-f`, `buck-g`, `buck-h`, `buck-e`, `ldo2`, and `ldo1`. The optional `richtek,mtp-sel-high` property selects the MTP bank used for enable/vsel controls.

## Risks
Hidden-page reads are required to know which regulators exist; failures abort probe. `cfg.regmap` is not explicitly set before registration in this file, so operation correctness depends on regulator registration deriving regmap another way or this being a defect. IRQ setup is unconditional and uses `i2c->irq`. The dynamic `rdesc` pointer array is only initialized for used entries; code must not inspect unused entries.

## Test/Build Signals
Build with I2C, regmap, IRQ, OF regulator, and regulator support. Runtime tests should cover hidden-page entry/exit, each buck phase topology, fixed versus adjustable LDO detection, MTP high/low selection, regulator registration count, buck ramp/mode/suspend ops, IRQ mask setup, and notifier events for UV, OV, and hot-die interrupts.
