# Research: sources/linux/drivers/reset/reset-berlin.c

## Purpose
This file implements the Marvell/Synaptics Berlin reset controller. It provides pulse-style resets through a parent syscon regmap.

## Important APIs/data structures
`struct berlin_reset_priv` stores a `reset_controller_dev` and regmap. `berlin_reset_xlate()` uses two reset cells: register offset and bit. `BERLIN_MAX_RESETS` limits bit number to 32.

## Control flow
Probe obtains the parent node regmap, configures two-cell translation, and registers the controller. Reset translation validates the bit and encodes offset and bit. Reset writes the bit mask to the selected register offset.

## Dependencies
The driver depends on OF, platform bus, syscon/regmap, and reset-controller APIs.

## Integration points
The OF compatible is `marvell,berlin2-reset`. Consumers provide offset/bit reset specifiers.

## Risks
Only `.reset` is implemented, so assert/deassert consumers are unsupported. The driver uses manual `reset_controller_register()` instead of devm registration.

## Test/build signals
Built by `CONFIG_RESET_BERLIN`. Probe success requires the parent node to be a valid syscon regmap.
