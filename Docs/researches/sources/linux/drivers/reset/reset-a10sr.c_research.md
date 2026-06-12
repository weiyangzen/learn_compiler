# Research: sources/linux/drivers/reset/reset-a10sr.c

## Purpose
This file implements reset control for the Altera Arria10 System Resource chip. It exposes external peripheral PHY reset lines through the reset framework using the parent MFD regmap.

## Important APIs/data structures
`struct a10sr_reset` stores a `reset_controller_dev` and regmap. `a10sr_reset_shift()` converts reset ID to bit position. `a10sr_reset_ops` supports assert, deassert, and status.

## Control flow
Probe retrieves parent MFD data with `dev_get_drvdata()`, copies its regmap, configures reset-controller metadata, and registers with `devm_reset_controller_register()`. Reset updates modify the relevant regmap bit; status reads the same register and returns whether the line is asserted.

## Dependencies
The driver depends on the Altera A10SR MFD parent, regmap, OF/platform matching, and reset-controller APIs.

## Integration points
The OF compatible is `altr,a10sr-reset`. Kconfig symbol `RESET_A10SR` depends on `MFD_ALTERA_A10SR` or `COMPILE_TEST`.

## Risks
The hardware polarity is encoded in `a10sr_reset_update()` as assert clearing the bit and deassert setting it; polarity misunderstandings would invert consumers. Parent driver data must be present and valid.

## Test/build signals
Built by `CONFIG_RESET_A10SR`. Probe success requires an MFD parent exposing `struct altr_a10sr` with a regmap.
