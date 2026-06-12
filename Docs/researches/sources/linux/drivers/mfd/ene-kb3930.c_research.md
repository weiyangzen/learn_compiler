# Research: sources/linux/drivers/mfd/ene-kb3930.c

## Purpose
This file implements an I2C MFD driver for the ENE KB3930 embedded controller, currently supporting the Dell Wyse Ariel board model. It exposes EC RAM through regmap, registers board-specific LED and power child devices, and can provide restart and poweroff control through GPIO signaling.

## Important APIs/Data Structures
- `struct kb3930` stores the I2C client, EC RAM regmap, and optional off GPIO descriptors.
- `kb3930_ram_regmap_config` implements 8-bit EC RAM access through custom `reg_read` and `reg_write` callbacks.
- `kb3930_ec_ram_reg_read()` and `kb3930_ec_ram_reg_write()` multiplex EC RAM access through I2C registers `EC_RAM_IN`, `EC_RAM_OUT`, and `EC_DATA_IN`.
- `ariel_ec_cells` registers `dell-wyse-ariel-led` and `dell-wyse-ariel-power`.

## Control Flow
Probe allocates state, initializes the custom regmap, reads `EC_MODEL`, and only continues for model `'J'`. It registers Ariel child cells. If the node is a system power controller, it obtains optional `off-gpios`; with valid GPIOs it registers a restart handler and, if free, assigns `pm_power_off`. Restart and poweroff both call `kb3930_off()`, which drives mode GPIO and toggles a wave GPIO forever to signal the EC. Remove unregisters restart/poweroff hooks.

## Dependencies
- I2C SMBus word operations, regmap custom bus callbacks, GPIO descriptor APIs, MFD core, reboot notifier, OF system-power-controller helper.

## Integration Points
- Device tree compatible `ene,kb3930`.
- Child drivers bind to the Ariel-specific MFD cell names.
- System restart and poweroff integrate with kernel reboot and `pm_power_off` paths.

## Risks
- Poweroff/restart intentionally loops forever after signaling the EC; it must only run on supported hardware.
- Only model `'J'` is accepted, so other KB3930 boards require new child definitions.
- `kb3930_power_off` is a global pointer, so multiple controllers would not be independent.

## Test/Build Signals
- Build signal is the `module_i2c_driver(kb3930_driver)` registration.
- Runtime probe should create child devices only after reading model `'J'`.
- Poweroff/restart behavior must be validated on target hardware because the terminal state is non-returning.
